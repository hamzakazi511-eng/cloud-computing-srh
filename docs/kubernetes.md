# Session 4: the generator on GKE

## kubectl get pods -o wide

Taken in step 7, with the deployment scaled to 3 replicas:

    NAME                        READY   STATUS    RESTARTS   AGE     IP           NODE                             NOMINATED NODE   READINESS GATES
    generator-d4cbdcc58-8512s   1/1     Running   0          49s     10.92.0.17   gke-freight-main-0529a5c1-g8n6   <none>           <none>
    generator-d4cbdcc58-f6p62   1/1     Running   0          49s     10.92.0.16   gke-freight-main-0529a5c1-g8n6   <none>           <none>
    generator-d4cbdcc58-jd6j6   1/1     Running   0          7m53s   10.92.0.15   gke-freight-main-0529a5c1-g8n6   <none>           <none>

## kubectl rollout history deployment/generator

    deployment.apps/generator 
    REVISION  CHANGE-CAUSE
    2         <none>
    3         <none>
    

## Deleting the pod

After I deleted the pod generator-d4cbdcc58-bgs96, a new pod (generator-d4cbdcc58-jd6j6) was Running within about a second. I never told Kubernetes to restart anything: the Deployment declares one replica, and when the actual count dropped to zero, its controller created a new pod to bring the actual state back to the desired state.
