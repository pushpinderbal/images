FROM amazon/aws-cli:latest@sha256:6666d51cf623c206e4539b35bcedffa80114c2440a0322bf268921e7565b8ec9 AS aws
FROM bitnami/kubectl:latest@sha256:0f8dfc72d1fd8731347148ad1cb821c5053af1defea41d1500b37e5af9d61316 AS kube

FROM aws
COPY --from=kube /opt/bitnami/kubectl/bin/kubectl /usr/local/bin/kubectl
ENTRYPOINT []
CMD ["/bin/bash"]
