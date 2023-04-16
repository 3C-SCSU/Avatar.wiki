Using the deployment files will require having your server configured and either Podman or Kubernetes installed. For help with server configuration, Podman, or Kubernetes see other sections of the Wiki. 

If you just want to use the files, follow the below section to run the files using Podman.

> ## Steps: 
> 
>  1. Copy the `deployment` directory onto your server
>  2. First run the pvc.yaml with the command  
   
           podman play kube pvc.yaml
>  3. Next deploy your pod with  

           podman play kube k8s.yaml
>  4. Find the Jupyter token using 

          podman logs --tail 3 <container id> 
>  5. Access the VPS hosted Jupyter session by entering 

         <Your VPS IP>:10000/lab<tokenfrom step 4>

## What do the Deployment files create

 ### pvc.yaml
 
 pvc.yaml creates a 1gi persistent volume named `notebook`. This is used to store Jupyter notebook details between sessions, and if the pod crashes should allow the notebooks to be reloaded into a new instance of the pod. If you need to back up these notebooks, the default location is: `/var/lib/containers/storage/volumes/notebook-pvc/_data`