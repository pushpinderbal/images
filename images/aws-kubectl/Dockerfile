FROM amazon/aws-cli:latest@sha256:60216609894490414bd7b7e59738bd5fccbc885d131dd2d862c704766307c25d AS aws
FROM bitnami/kubectl:latest@sha256:dcd171e373cc4d94003388f7f63aa95a67ec17aef68cdb65f122ee324d72da3f AS kube

FROM aws
COPY --from=kube /opt/bitnami/kubectl/bin/kubectl /usr/local/bin/kubectl
ENTRYPOINT []
CMD ["/bin/bash"]
