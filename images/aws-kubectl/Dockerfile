FROM amazon/aws-cli:latest@sha256:907b541299a1205cec6fb80ac7c4aec3c7bff7159b1cf5e2241a03fe253e60a1 AS aws
FROM bitnami/kubectl:latest@sha256:0f8dfc72d1fd8731347148ad1cb821c5053af1defea41d1500b37e5af9d61316 AS kube

FROM aws
COPY --from=kube /opt/bitnami/kubectl/bin/kubectl /usr/local/bin/kubectl
ENTRYPOINT []
CMD ["/bin/bash"]
