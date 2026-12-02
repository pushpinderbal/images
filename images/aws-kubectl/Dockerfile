FROM amazon/aws-cli:latest@sha256:2de590534d04800079d89d571cd7721f7e4b17112e8775e4f7f1fc68609de6cc AS aws
FROM bitnami/kubectl:latest@sha256:2e3118eead7cc4090a4a682f39b6532e8788955b3560e24694255d5bf6760e07 AS kube

FROM aws
COPY --from=kube /opt/bitnami/kubectl/bin/kubectl /usr/local/bin/kubectl
ENTRYPOINT []
CMD ["/bin/bash"]
