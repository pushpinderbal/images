FROM amazon/aws-cli:latest@sha256:376715c9991e3370ee6580edaf4eaf488a4d9a04274b35bd9db76771f9e0d959 AS aws
FROM bitnami/kubectl:latest@sha256:0f8dfc72d1fd8731347148ad1cb821c5053af1defea41d1500b37e5af9d61316 AS kube

FROM aws
COPY --from=kube /opt/bitnami/kubectl/bin/kubectl /usr/local/bin/kubectl
ENTRYPOINT []
CMD ["/bin/bash"]
