# GPU Kubernetes clusters on Nectar with OpenStack Magnum

A brief guide to how we have configured OpenStack COE/Magnum to support our NVidia GPU hardware and run our GPUGPU/ML pipelines on it.

Owen Kaluza, Monash University 8/12/2022

## Intro

Assumed Prior Knowlege: able to get credentials, install requirements and launch a K8s cluster with OpenStack via command line, able to deploy and configure helm charts on K8s.

Requirements: access to Nectar OpenStack, access to a GPU powered instance flavour (We have GPU hardware via a special allocation at Monash, to create a GPU cluster you need access to a GPU powered flavour on the Nectar cloud)

## OpenStack Magnum

What it does, how we are using it, creating a template, using existing templates, note about the new 1.23 templates and issues we've had. (More info?)

## OpenStack magnum nodegroups - a brief primer

## NVidia GPU Operator

https://github.com/NVIDIA/gpu-operator

- Using the helm chart
- Modifications for OpenStack Magnum on Nectar
- About our image builds and different kernel/driver version combinations

https://github.com/AuScalableDroneCloud/nvidia-driver-build-fedora/pkgs/container/driver

## GPU support in Jupyterhub and other docker images

Using NVidia's base images instead of default Ubuntu images

Our automated pipeline builds and how we are creating our Jupyterhub images with GPU enabled

- https://github.com/orgs/AuScalableDroneCloud/packages
- https://github.com/AuScalableDroneCloud/pipelines/pkgs/container/pipeline-gpu
- https://github.com/AuScalableDroneCloud/pipelines/pkgs/container/pipeline-ml
