## Documentation - [Configure Multiple Schedulers](https://kubernetes.io/docs/tasks/extend-kubernetes/configure-multiple-schedulers/)

## Deployment config 
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-scheduler
  namespace: kube-system
  uid: e161caad-6446-45e6-b197-0bac4bd2fde2
  resourceVersion: '577877'
  generation: 1
  creationTimestamp: '2022-09-03T05:06:56Z'
  labels:
    component: scheduler
    tier: control-plane
  annotations:
    deployment.kubernetes.io/revision: '1'
  managedFields:
    - manager: kube-controller-manager
      operation: Update
      apiVersion: apps/v1
      time: '2022-09-03T05:06:56Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:metadata:
          f:annotations:
            .: {}
            f:deployment.kubernetes.io/revision: {}
        f:status:
          f:conditions:
            .: {}
            k:{"type":"Available"}:
              .: {}
              f:lastTransitionTime: {}
              f:lastUpdateTime: {}
              f:message: {}
              f:reason: {}
              f:status: {}
              f:type: {}
            k:{"type":"Progressing"}:
              .: {}
              f:lastTransitionTime: {}
              f:lastUpdateTime: {}
              f:message: {}
              f:reason: {}
              f:status: {}
              f:type: {}
          f:observedGeneration: {}
          f:replicas: {}
          f:unavailableReplicas: {}
          f:updatedReplicas: {}
      subresource: status
    - manager: kubectl-create
      operation: Update
      apiVersion: apps/v1
      time: '2022-09-03T05:06:56Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:metadata:
          f:labels:
            .: {}
            f:component: {}
            f:tier: {}
        f:spec:
          f:progressDeadlineSeconds: {}
          f:replicas: {}
          f:revisionHistoryLimit: {}
          f:selector: {}
          f:strategy:
            f:rollingUpdate:
              .: {}
              f:maxSurge: {}
              f:maxUnavailable: {}
            f:type: {}
          f:template:
            f:metadata:
              f:labels:
                .: {}
                f:component: {}
                f:tier: {}
                f:version: {}
            f:spec:
              f:containers:
                k:{"name":"kube-second-scheduler"}:
                  .: {}
                  f:command: {}
                  f:image: {}
                  f:imagePullPolicy: {}
                  f:livenessProbe:
                    .: {}
                    f:failureThreshold: {}
                    f:httpGet:
                      .: {}
                      f:path: {}
                      f:port: {}
                      f:scheme: {}
                    f:initialDelaySeconds: {}
                    f:periodSeconds: {}
                    f:successThreshold: {}
                    f:timeoutSeconds: {}
                  f:name: {}
                  f:readinessProbe:
                    .: {}
                    f:failureThreshold: {}
                    f:httpGet:
                      .: {}
                      f:path: {}
                      f:port: {}
                      f:scheme: {}
                    f:periodSeconds: {}
                    f:successThreshold: {}
                    f:timeoutSeconds: {}
                  f:resources:
                    .: {}
                    f:requests:
                      .: {}
                      f:cpu: {}
                  f:securityContext:
                    .: {}
                    f:privileged: {}
                  f:terminationMessagePath: {}
                  f:terminationMessagePolicy: {}
                  f:volumeMounts:
                    .: {}
                    k:{"mountPath":"/etc/kubernetes/my-scheduler"}:
                      .: {}
                      f:mountPath: {}
                      f:name: {}
              f:dnsPolicy: {}
              f:restartPolicy: {}
              f:schedulerName: {}
              f:securityContext: {}
              f:serviceAccount: {}
              f:serviceAccountName: {}
              f:terminationGracePeriodSeconds: {}
              f:volumes:
                .: {}
                k:{"name":"config-volume"}:
                  .: {}
                  f:configMap:
                    .: {}
                    f:defaultMode: {}
                    f:name: {}
                  f:name: {}
  selfLink: /apis/apps/v1/namespaces/kube-system/deployments/my-scheduler
status:
  observedGeneration: 1
  replicas: 1
  updatedReplicas: 1
  unavailableReplicas: 1
  conditions:
    - type: Available
      status: 'False'
      lastUpdateTime: '2022-09-03T05:06:56Z'
      lastTransitionTime: '2022-09-03T05:06:56Z'
      reason: MinimumReplicasUnavailable
      message: Deployment does not have minimum availability.
    - type: Progressing
      status: 'False'
      lastUpdateTime: '2022-09-03T05:16:57Z'
      lastTransitionTime: '2022-09-03T05:16:57Z'
      reason: ProgressDeadlineExceeded
      message: ReplicaSet "my-scheduler-655f8b5fd" has timed out progressing.
spec:
  replicas: 1
  selector:
    matchLabels:
      component: scheduler
      tier: control-plane
  template:
    metadata:
      creationTimestamp: null
      labels:
        component: scheduler
        tier: control-plane
        version: second
    spec:
      volumes:
        - name: config-volume
          configMap:
            name: my-scheduler-config
            defaultMode: 420
      containers:
        - name: kube-second-scheduler
          image: sunilnagavelli/custom-kube-scheduler:1.0
          command:
            - /usr/local/bin/kube-scheduler
            - '--config=/etc/kubernetes/my-scheduler/my-scheduler-config.yaml'
          resources:
            requests:
              cpu: 100m
          volumeMounts:
            - name: config-volume
              mountPath: /etc/kubernetes/my-scheduler
          livenessProbe:
            httpGet:
              path: /healthz
              port: 10259
              scheme: HTTPS
            initialDelaySeconds: 15
            timeoutSeconds: 1
            periodSeconds: 10
            successThreshold: 1
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /healthz
              port: 10259
              scheme: HTTPS
            timeoutSeconds: 1
            periodSeconds: 10
            successThreshold: 1
            failureThreshold: 3
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
          imagePullPolicy: IfNotPresent
          securityContext:
            privileged: false
      restartPolicy: Always
      terminationGracePeriodSeconds: 30
      dnsPolicy: ClusterFirst
      serviceAccountName: my-scheduler
      serviceAccount: my-scheduler
      securityContext: {}
      schedulerName: default-scheduler
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
  revisionHistoryLimit: 10
  progressDeadlineSeconds: 600
```

### `make cross` error
```
$ make cross
+++ [0903 11:42:17] Building go targets for darwin/amd64
    k8s.io/kubernetes/hack/make-rules/helpers/go2make (non-static)
grep: /proc/meminfo: No such file or directory
grep: /proc/meminfo: No such file or directory
+++ [0903 11:42:42] Multiple platforms requested and available 32G >= threshold 20G, building platforms in parallel
+++ [0903 11:42:42] Building go targets for {linux/amd64 linux/arm linux/arm64 linux/s390x linux/ppc64le} in parallel (output will appear in a burst when complete):
    cmd/kube-proxy
    cmd/kube-apiserver
    cmd/kube-controller-manager
    cmd/kubelet
    cmd/kubeadm
    cmd/kube-scheduler
    vendor/k8s.io/component-base/logs/kube-log-runner
    vendor/k8s.io/kube-aggregator
    vendor/k8s.io/apiextensions-apiserver
    cluster/gce/gci/mounter
+++ [0903 11:42:42] linux/amd64: build started
    k8s.io/kubernetes/cmd/kube-proxy (static)
    k8s.io/kubernetes/cmd/kube-apiserver (static)
    k8s.io/kubernetes/cmd/kube-controller-manager (static)
    k8s.io/kubernetes/cmd/kubelet (non-static)
    k8s.io/kubernetes/cmd/kubeadm (static)
    k8s.io/kubernetes/cmd/kube-scheduler (static)
    k8s.io/component-base/logs/kube-log-runner (static)
    k8s.io/kube-aggregator (non-static)
    k8s.io/apiextensions-apiserver (non-static)
    k8s.io/kubernetes/cluster/gce/gci/mounter (non-static)
# runtime/cgo
cgo: C compiler "x86_64-linux-gnu-gcc" not found: exec: "x86_64-linux-gnu-gcc": executable file not found in $PATH
!!! [0903 11:50:47] Call tree:
!!! [0903 11:50:47]  1: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:762 kube::golang::build_some_binaries(...)
!!! [0903 11:50:47]  2: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:901 kube::golang::build_binaries_for_platform(...)
!!! [0903 11:50:47]  3: hack/make-rules/build.sh:27 kube::golang::build_binaries(...)
+++ [0903 11:42:42] linux/arm: build started
    k8s.io/kubernetes/cmd/kube-proxy (static)
    k8s.io/kubernetes/cmd/kube-apiserver (static)
    k8s.io/kubernetes/cmd/kube-controller-manager (static)
    k8s.io/kubernetes/cmd/kubelet (non-static)
    k8s.io/kubernetes/cmd/kubeadm (static)
    k8s.io/kubernetes/cmd/kube-scheduler (static)
    k8s.io/component-base/logs/kube-log-runner (static)
    k8s.io/kube-aggregator (non-static)
    k8s.io/apiextensions-apiserver (non-static)
    k8s.io/kubernetes/cluster/gce/gci/mounter (non-static)
# runtime/cgo
cgo: C compiler "arm-linux-gnueabihf-gcc" not found: exec: "arm-linux-gnueabihf-gcc": executable file not found in $PATH
!!! [0903 11:50:47] Call tree:
!!! [0903 11:50:47]  1: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:762 kube::golang::build_some_binaries(...)
!!! [0903 11:50:47]  2: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:901 kube::golang::build_binaries_for_platform(...)
!!! [0903 11:50:47]  3: hack/make-rules/build.sh:27 kube::golang::build_binaries(...)
+++ [0903 11:42:42] linux/arm64: build started
    k8s.io/kubernetes/cmd/kube-proxy (static)
    k8s.io/kubernetes/cmd/kube-apiserver (static)
    k8s.io/kubernetes/cmd/kube-controller-manager (static)
    k8s.io/kubernetes/cmd/kubelet (non-static)
    k8s.io/kubernetes/cmd/kubeadm (static)
    k8s.io/kubernetes/cmd/kube-scheduler (static)
    k8s.io/component-base/logs/kube-log-runner (static)
    k8s.io/kube-aggregator (non-static)
    k8s.io/apiextensions-apiserver (non-static)
    k8s.io/kubernetes/cluster/gce/gci/mounter (non-static)
# runtime/cgo
cgo: C compiler "aarch64-linux-gnu-gcc" not found: exec: "aarch64-linux-gnu-gcc": executable file not found in $PATH
!!! [0903 11:50:47] Call tree:
!!! [0903 11:50:47]  1: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:762 kube::golang::build_some_binaries(...)
!!! [0903 11:50:47]  2: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:901 kube::golang::build_binaries_for_platform(...)
!!! [0903 11:50:47]  3: hack/make-rules/build.sh:27 kube::golang::build_binaries(...)
+++ [0903 11:42:42] linux/s390x: build started
    k8s.io/kubernetes/cmd/kube-proxy (static)
    k8s.io/kubernetes/cmd/kube-apiserver (static)
    k8s.io/kubernetes/cmd/kube-controller-manager (static)
    k8s.io/kubernetes/cmd/kubelet (non-static)
    k8s.io/kubernetes/cmd/kubeadm (static)
    k8s.io/kubernetes/cmd/kube-scheduler (static)
    k8s.io/component-base/logs/kube-log-runner (static)
    k8s.io/kube-aggregator (non-static)
    k8s.io/apiextensions-apiserver (non-static)
    k8s.io/kubernetes/cluster/gce/gci/mounter (non-static)
# runtime/cgo
cgo: C compiler "s390x-linux-gnu-gcc" not found: exec: "s390x-linux-gnu-gcc": executable file not found in $PATH
!!! [0903 11:50:47] Call tree:
!!! [0903 11:50:47]  1: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:762 kube::golang::build_some_binaries(...)
!!! [0903 11:50:47]  2: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:901 kube::golang::build_binaries_for_platform(...)
!!! [0903 11:50:47]  3: hack/make-rules/build.sh:27 kube::golang::build_binaries(...)
+++ [0903 11:42:42] linux/ppc64le: build started
    k8s.io/kubernetes/cmd/kube-proxy (static)
    k8s.io/kubernetes/cmd/kube-apiserver (static)
    k8s.io/kubernetes/cmd/kube-controller-manager (static)
    k8s.io/kubernetes/cmd/kubelet (non-static)
    k8s.io/kubernetes/cmd/kubeadm (static)
    k8s.io/kubernetes/cmd/kube-scheduler (static)
    k8s.io/component-base/logs/kube-log-runner (static)
    k8s.io/kube-aggregator (non-static)
    k8s.io/apiextensions-apiserver (non-static)
    k8s.io/kubernetes/cluster/gce/gci/mounter (non-static)
# runtime/cgo
cgo: C compiler "powerpc64le-linux-gnu-gcc" not found: exec: "powerpc64le-linux-gnu-gcc": executable file not found in $PATH
!!! [0903 11:50:47] Call tree:
!!! [0903 11:50:47]  1: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:762 kube::golang::build_some_binaries(...)
!!! [0903 11:50:47]  2: /Users/sunil/k8s/scheduler-extender/kubernetes/hack/lib/golang.sh:901 kube::golang::build_binaries_for_platform(...)
!!! [0903 11:50:47]  3: hack/make-rules/build.sh:27 kube::golang::build_binaries(...)
!!! [0903 11:50:47] Call tree:
!!! [0903 11:50:47]  1: hack/make-rules/build.sh:27 kube::golang::build_binaries(...)
make[1]: *** [all] Error 1
make: *** [cross] Error 1
```