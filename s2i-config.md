apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: simple-express
  namespace: simple-express
spec:
  nodeSelector: null
  output:
    to:
      kind: ImageStreamTag
      name: 'simple-express:latest'
  runPolicy: Serial
  source:
    git:
      ref: master
      uri: 'https://github.com/sarangan/simple-express.git'
    type: Git
  strategy:
    sourceStrategy:
      from:
        kind: ImageStreamTag
        name: 'nodejs:10'
        namespace: openshift
    type: Source
  triggers:
    - imageChange:
        type: ImageChange
    - type: ConfigChange
    - generic:
        secret: b7cd86929fa0bbb4
      type: Generic
    - github:
        secret: dda41b7644137353
      type: GitHub
status:
  lastVersion: 1
