# GPU Kubernetes clusters on Nectar with OpenStack Magnum

A brief guide to how we have configured OpenStack COE/Magnum to support our NVidia GPU hardware and run our GPUGPU/ML pipelines on it.

Owen Kaluza, Monash University 8/12/2022

## Intro

Assumed Prior Knowledge:
- able to get credentials, install requirements and launch a K8s cluster with OpenStack via command line
- able to deploy and configure helm charts on K8s.

Requirements:
- access to Nectar OpenStack with COE service and required network resources in allocation request
- access to a GPU powered instance flavour (We have GPU hardware via a special allocation at Monash, to create a GPU cluster you need access to a GPU powered flavour on the Nectar cloud)

## OpenStack Magnum

Spins up K8s clusters for us using OpenStack APIs and resources. It works really nicely and provides a working cluster with little effort, it can be a bit quirky at times (network issues: `kubectl -n kube-system delete pod -l app=flannel`), debugging problems can be difficult.

To launch our clusters for ASDC we use a script which creates a custom template and then use that to spin up the cluster

https://github.com/AuScalableDroneCloud/DronesVL

See asdc_run.sh

Useful commands
```
#List clusters
openstack coe cluster list

#List templates
openstack coe cluster template list

#Get template details (eg: for reference to create our own below)
openstack coe cluster template show kubernetes-monash-02-v1.21.1

#Create a template - note floating-ip-disabled, with this ensure $LABELS contains "master_lb_floating_ip_enabled=true"
openstack coe cluster template create $TEMPLATE --image $IMAGE --keypair $KEYPAIR \
    --external-network $NETWORK --floating-ip-disabled --master-lb-enabled \
    --flavor $APP_FLAVOUR --master-flavor $MASTER_FLAVOUR \
    --docker-volume-size $DOCKER_VOL_SIZE --docker-storage-driver overlay2 \
    --network-driver $NWDRIVER --coe kubernetes --volume-driver cinder
    --coe kubernetes --labels $LABELS"

#Example with our settings
openstack coe cluster template create asdc-k8s-dev-template --image fedora-coreos-35 --keypair ASDC_ODM \
     --external-network monash --floating-ip-disabled --master-lb-enabled \
    --flavor m3.xlarge --master-flavor m3.small \ 
    --docker-volume-size 50 --docker-storage-driver overlay2 \
    --network-driver flannel --coe kubernetes --volume-driver cinder \
    --coe kubernetes --labels container_infra_prefix=registry.rc.nectar.org.au/nectarmagnum/,kube_tag=v1.23.8,flannel_tag=v0.18.1,master_lb_floating_ip_enabled=true,docker_volume_type=standard,availability_zone=monash-02,cinder_csi_enabled=true

#Create a cluster with template
openstack coe cluster create --cluster-template $TEMPLATE --keypair $KEYPAIR \
    --master-count $MASTER_NODES --node-count $APP_NODES $CLUSTER

#Show cluster details
openstack coe cluster show $CLUSTER

#Get the kubeconfig (writes ./config)
openstack coe cluster config $CLUSTER

#Set KUBECONFIG and list the nodes
export KUBECONFIG=`pwd`/config
kubectl get nodes
```

The example templates at: https://dashboard.rc.nectar.org.au/project/cluster_templates provide the base parameters.
Each version of Kubernetes needs a specific image:
- v1.21.1 - [fedora-coreos-32](https://dashboard.rc.nectar.org.au/project/images/fedora-coreos-32/)
- v1.23.8 - [fedora-coreos-35](https://dashboard.rc.nectar.org.au/project/images/fedora-coreos-35/)

Firstly, the container image is not something you can change, so I had to learn about Fedora CoreOS, which caused me some confusion when I started as there had been a recent merge of two projects (Fedora Atomic and CoreOS), making it difficult to get relevant search results. It is only loosely related to the old CoreOS and is basically an immutable container optimised version of Fedora.
This makes it difficult to debug and test certain things as you can't just install some packages in the node, everything needs to run in a container, eventually you get used to it, and when things are running well you shouldn't be messing with the nodes anyway.

## GPUs on K8s - how?

1. Need to use a GPU powered flavour for our instances to provides the physical GPU resource
2. Need to have the GPU drivers installed on the nodes
3. Need to be able to connect to the drivers in containers running in pods

## 1. Get our GPU instances running

In all the provided templates and examples for openstack magnum, you only have the option of selecting an image flavour for the "master" node and the "minion" nodes.
Assuming we have a GPU flavour, we can launch our base cluster using this flavour for the nodes, everything will be running on our GPU hardware.
If a computationally intensive job or an ML pipeline manages to crash the node (although resource limits should prevent this) then it will take out everything. 
Also not great for security to have jupyterhub pods running on the same nodes as our web apps.

So how can we use multiple flavours for minions? (eg: a standard node and a GPU powered node)

### OpenStack Magnum Nodegroups - a brief primer

This is not a well documented feature, but in practice I've found it works well and is stable: https://specs.openstack.org/openstack/magnum-specs/specs/stein/magnum-nodegroups.html

It is actually really nice when running, as we gain the abilities to spin up our GPU nodes separately, run separate GPU clusters for different types of hardware, the clusters can be brought down and spun up again or resized on the fly without effecting the main cluster and interrupting the web services.

```
#Show clusters including nodegroups
openstack stack list

#Create a nodegroup
#(Can also provide additional --labels key=value,key=value but MUST also use --merge-labels or will overwrite defaults!)
openstack coe nodegroup create $CLUSTER $NODEGROUP --flavor $FLAVOUR \
    --min-nodes 1 --node-count 2 --role $ROLE \
    --docker-volume-size ${CLUSTER_DOCKER_VOL_SIZE}

#Show details
openstack coe nodegroup show $CLUSTER $NODEGROUP

#Get nodes by $ROLE value we provided
kubectl get nodes -l magnum.openstack.org/role=$ROLE

#Then we can taint or label nodes as desired, eg:
kubectl label nodes $NODE hub.jupyter.org/node-purpose=user --overwrite

#Resize (to 3 nodes)
openstack coe cluster resize $CLUSTER --nodegroup $NODEGROUP 3

#Delete
openstack coe nodegroup delete $CLUSTER $NODEGROUP
```

## 2. Install GPU drivers - NVidia GPU Operator

https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/

Leads to https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/overview.html
This now suggests GPU Operator, which is the way to go. When I started on this in 2020 it wasn't so clear.

https://github.com/NVIDIA/gpu-operator

The documentation and quality has been constantly improving since I started using it in 2020, there's now a webinar here (I haven't watched it myself yet)
https://info.nvidia.com/how-to-use-gpus-on-kubernetes-webinar.html?ondemandrgt=yes#

There is a helm chart that will roll out everything we need
eg: (we are using fluxcd now but this is an example of a manual install)
```
helm install gpu-operator nvidia/gpu-operator --set driver.repository=ghcr.io/auscalabledronecloud --set driver.version=$NVIDIA_DRIVER --wait
```

Default values are here:
https://github.com/NVIDIA/gpu-operator/blob/master/deployments/gpu-operator/values.yaml

We make a few modifications, including changing the driver repo to our own repository ghcr.io/auscalabledronecloud.

```
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: gpu-operator
  namespace: gpu-operator
spec:
  releaseName: gpu-operator
  chart:
    spec:
      chart: gpu-operator
      sourceRef:
        kind: HelmRepository
        name: nvidia
        namespace: flux-system
      #Fix version: otherwise will upgrade automatically
      version: v22.9.0
  interval: 5m
  install:
    remediation:
      retries: 2
  # Default values
  values:
    # Values for gpu-operator.
    # This is a YAML-formatted file.
    # Declare variables to be passed into your templates.

    psp:
      enabled: true
      #enabled: false

    daemonsets:
      tolerations:
      #Ensure will run on compute cluster nodes
      - key: "compute"
        operator: "Exists"
        effect: "NoSchedule"

    operator:
      tolerations:
      #Ensure will run on compute cluster nodes
      - key: "compute"
        operator: "Exists"
        effect: "NoSchedule"

    #https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/gpu-operator-mig.html
    mig:
      strategy: none
      #strategy: mixed
      #strategy: single

    driver:
      #repository: nvcr.io/nvidia
      repository: ghcr.io/auscalabledronecloud
      version: "515.86.01"

    node-feature-discovery:
      worker:
        tolerations:
        #Ensure will run on compute cluster nodes (this matches our nodegroup "role" tag)
        - key: "compute"
          operator: "Exists"
          effect: "NoSchedule"

```

The reason for this is the kernel version of the driver build must match that of our fedora-coreos-3# images, I found that none of the provided images would work on our OpenStack cluster. (This could have changed, I'll update this info if I find otherwise)

We use this repo to build a custom image with the kernel version in the fedora image provide by Nectar OpenStack and the NVidia driver version we want.

https://github.com/AuScalableDroneCloud/nvidia-driver-build-fedora

Images are published here and are public:

https://github.com/AuScalableDroneCloud/nvidia-driver-build-fedora/pkgs/container/driver

For the currently supported kubernetes on Nectar, the recommended prebuilt drivers are:
- v1.21.1 - [fedora-coreos-32](https://dashboard.rc.nectar.org.au/project/images/fedora-coreos-32/) - 460.32.03 - ghcr.io/auscalabledronecloud/driver:460.32.03-fedora32
- v1.23.8 - [fedora-coreos-35](https://dashboard.rc.nectar.org.au/project/images/fedora-coreos-35/) - 515.86.01 - ghcr.io/auscalabledronecloud/driver:515.86.01-fedora35

(Note: there are some combinations that have been built but will not work, fedora 35 is required for the 515 driver for example, above images are known to work)

## 3. GPU support in Jupyterhub and other docker images

Once gpu operator is up and running, pods running on those nodes should have access to the GPU hardware and the driver running on the node, but still need NVidia driver software in order to connect to the driver and use it -  the best way is to build your docker image using one of the NVidia base images.

Note that your driver version limits the cuda version you can use, I found CUDA 11.2 worked well on 460.32.03, to use cuda 11.7+ requires the 515.86.01 driver, and thus the newer K8s 1.23.

You need to find the NVidia image matching your desired cuda version and base OS and build from there, search tags here: eg: https://hub.docker.com/r/nvidia/cuda/tags?page=1&name=11.8.0-cudnn

For example, [OpenDroneMap](https://github.com/OpenDroneMap/ODM) (which we use for our photogrammetry pipelines) bases their gpu image on cuda 11.2 https://github.com/OpenDroneMap/ODM/blob/master/gpu.Dockerfile

### Requesting GPU resources
If a GPU is requested in a pod, eg:
```
       resources:
        limits:
          nvidia.com/gpu: 1
```
This GPU resource will be consumed and not available to other pods. This isn't necessary if we want to share GPU access rather than allocate to specific pods, the unconsumed GPU resources on the node will still be available.

## Using GPUs in JupyterHub

In order to provide GPU access in our JupyterHub instance, we are using NVidia's base images instead of default Ubuntu images to build some custom user images for Jupyterhub https://github.com/jupyter/docker-stacks

Our automated pipeline builds and how we are creating our Jupyterhub images with GPU enabled

- https://github.com/orgs/AuScalableDroneCloud/packages
- https://github.com/AuScalableDroneCloud/pipelines/pkgs/container/pipeline-gpu
- https://github.com/AuScalableDroneCloud/pipelines/pkgs/container/pipeline-ml

You can see the build script here https://github.com/AuScalableDroneCloud/pipelines/blob/main/.github/workflows/build-images.yaml

Which calls https://github.com/AuScalableDroneCloud/pipelines/blob/main/update_base.sh

The key element being build_args: `ROOT_CONTAINER=nvidia/cuda:11.7.0-cudnn8-runtime-ubuntu22.04`
A recent update to the jupyterhub project docker-stacks repo made everything much easier by supporting ROOT_CONTAINER and BASE_CONTAINER args for all their Dockerfiles. 

So we build their docker-stacks-foundation, base-notebook and minimal-notebook images using ROOT_CONTAINER set to the desired nvidia/cuda image to use as the base for all our GPU powered images.
At the moment we are providing three images for our jupyter environments:
- base : ubuntu:22.04 + minimal-notebook + our base dockerfile - CPU only base environment
- gpu : ubuntu:22.04 + cuda:11.7 + minimal-notebook +  our base dockerfile - GPU base environment
- ml : as above + our ml tools dockerfile  - ML + GPU base environment

## Try it / Demo

Not publicly released, so don't share around yet and things might break (AAF/google/github login). 

- https://asdc.cloud.edu.au/ - production environment, running K8s 1.21 with NVidia 460 driver - Jupyterhub, Experimental on menu
<!---
- https://dev.asdc.cloud.edu.au/ - this is our dev environment, running K8s 1.23 with NVidia 515 driver - ASDC Tools, Jupyterhub - gpu on menu
currently down due to volume claim mount issues on K8s 1.23
 -->

The code, everything here https://github.com/AuScalableDroneCloud but the live repo for continuous deployment via FluxCD is private and over time all the interesting things have moved into that. I want to make it open source but haven't worked out a model to release the code yet, probably will create a fork and keep the live repo private but I have been advised it's not good for security to have all this in the open... hmmm. 

## Future work

## Resource monitoring and allocation, quotas, etc

Everything is a bit laissez-faire at the moment, a lot of work will be needed to manage simultaneous jobs in an efficient manner once demand starts ramping up.

MIG - We have some A100 GPUs which allow division of a physical GPU into up to 7 smaller GPUs, this will be useful for managing resources but I haven't tried it out yet - see: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/gpu-sharing.html