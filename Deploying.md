Deploying

```mvn deploy -DaltSnapshotDeploymentRepository=w2-snapshots::https://npm-repo.node.aws.w2:8080/repository/snapshots/ -Djavax.net.ssl.trustStore=cacerts -Djavax.net.ssl.trustStorePassword=... -T 1C```