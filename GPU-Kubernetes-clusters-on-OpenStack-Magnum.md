# GPU Kubernetes clusters on Nectar with OpenStack Magnum

A brief guide to how we have configured OpenStack COE/Magnum to support our NVidia GPU hardware and run our GPUGPU/ML pipelines on it.

Owen Kaluza, Monash University 8/12/2022

## Intro

Assumed Prior Knowledge: able to get credentials, install requirements and launch a K8s cluster with OpenStack via command line, able to deploy and configure helm charts on K8s.

Requirements: access to Nectar OpenStack, access to a GPU powered instance flavour (We have GPU hardware via a special allocation at Monash, to create a GPU cluster you need access to a GPU powered flavour on the Nectar cloud)

## OpenStack Magnum

Spins up K8s clusters using OpenStack APIs and resources. Works really nicely and does a huge amount of work for us, if a bit quirky at times (`kubectl -n kube-system delete pod -l app=flannel`), debugging issues can be difficult though.

To launch our clusters for ASDC we use a script which creates a custom template and then use that to spin up the cluster

https://github.com/AuScalableDroneCloud/DronesVL

```
commands
```

The example templates at: https://dashboard.rc.nectar.org.au/project/cluster_templates provide the base parameters.
Each version of Kubernetes needs a specific image:
- v1.21.1 - [fedora-coreos-32](https://dashboard.rc.nectar.org.au/project/images/fedora-coreos-32/)
- v1.23.8 - [fedora-coreos-35](https://dashboard.rc.nectar.org.au/project/images/fedora-coreos-35/)

First thing I learned, the container image is not something you can change, so I had to learn about Fedora CoreOS, which caused me some confusion when I started as there had been a recent merge of two projects (Fedora Atomic and CoreOS), making it incredibly difficult to get relevant search results. It is only loosely related to the old CoreOS and is basically an immutable container optimised version of Fedora.
This makes it difficult to debug and test certain things as you can't just install some packages in the node, everything needs to run in a container, eventually you get used to it, and when things are running well you should never be messing around in the nodes anyway.

## OpenStack Magnum Nodegroups - a brief primer

In all the provided templates and examples, you only have the option of selecting an image flavour for the "master" node and the "minion" nodes.
So what if you want to use multiple flavours for minions? (eg: a standard node and a GPU powered node)

### Nodegroups to the rescue! 
This is not a well docoumented feature, but in practice it works well and is stable: https://specs.openstack.org/openstack/magnum-specs/specs/stein/magnum-nodegroups.html

It is actually really nice when running, as we gain the abilities to spin up our GPU nodes separately, run separate GPU clusters for different types of hardware, the clusters can be brought down and spun up again or resized on the fly without effecting the main cluster and interrupting the web services.

TODO: command examples

## GPUs on K8s - how?

1. Need to use a GPU powered flavour for our instances to provides the physical GPU resource
2. Need to have the GPU drivers installed on the nodes
3. Need to be able to connect to the drivers in containers running in pods

https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/
Leads to https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/overview.html
This now suggests GPU Operator, which is the way to go. When I started on this in 2020 it wasn't so clear unfortunately.

## NVidia GPU Operator

https://github.com/NVIDIA/gpu-operator

- Using the helm chart
- Modifications for OpenStack Magnum on Nectar
- About our image builds and different kernel/driver version combinations

https://github.com/AuScalableDroneCloud/nvidia-driver-build-fedora/pkgs/container/driver

## GPU support in Jupyterhub and other docker images

You need to find the right NVidia image and build from there, search tags here: eg: https://hub.docker.com/r/nvidia/cuda/tags?page=1&name=11.8.0-cudnn

Using NVidia's base images instead of default Ubuntu images for Jupyterhub https://github.com/jupyter/docker-stacks

Requesting GPUs in pods, eg:
```
       resources:
        limits:
          nvidia.com/gpu: 1
```
Note that this isn't necessary if we want to share GPU access rather than allocate to specific pods.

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

## Future work

## Resource monitoring and allocation, quotas, etc

Everything is a bit laissez-faire at the moment, a lot of work will be needed to manage simultaneous workflows in an efficient manner once demand starts ramping up.