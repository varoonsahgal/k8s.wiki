## Lab 3: Kubernetes and pod exercise

1. First, ensure that you have Kubernetes up and running Docker Desktop! Also ensure that your K8s context in Docker Desktop is
set to “Docker Desktop” and not to a Walmart cluster.
2. Copy the contents from the pod.yaml file here over to the same folder locally that you used for the last lab: [pod.yaml](https://gecgithub01.walmart.com/developer-portal/wcnp-dd- files/blob/master/pod.yaml)
https://gecgithub01.walmart.com/developer-portal/wcnp-dd- files/blob/master/pod.yaml
3. Inside your terminal, cd to the directory where you created that pod.yaml and then run this kubectl command `kubectl apply -f pod.yaml` to apply that file – basically that creates a k8s pod with the Docker image specified inside the pod.yaml file.
4. Let’s do a `kubectl get all` or `kubectl get pods` to view it
5. Use `kubectl describe pod <name>` to get more info about the pod
6. Now, lets launch a shell inside our pod to play around.  Run this command: 

`kubectl exec -it my-nginx-pod -- /bin/bash`

7. Once inside the pod, try running `curl http://localhost`
1. But, it will complain that curl is not found!
2. So, we can use apt – advanced package tool – which is used to
install/remove software on various Linux distros
3. Now, do apt-get update
4. Then, run apt-get install curl
5. Finally, try to curl localhost again
6. You should get a response this time w/ the nginx default html!
7. Type “exit” to leave the shell
8. Question: If I delete the pod, do another apply to create a new one, will
the curl library still be there inside the new pod?
9. Takeaway from lab: we don’t yet have a way of accessing the pod from our
own browser – we haven’t exposed it through a service. That’s coming up!