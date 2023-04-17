Using the deployment files will require having your server configured and either Podman or Kubernetes installed. For help with server configuration, Podman, or Kubernetes see other sections of the Wiki. 

If you just want to use the files, follow the below section to run the files using Podman.

> ## Steps: 
> 
>  1. Copy the `deployment` directory onto your server and then navigate inside it using `cd <path to where deployment was copied>` 
>  2. First run the pvc.yaml with the command  
   
           podman play kube pvc.yaml
>  3. Next deploy your pod with  

           podman play kube k8s.yaml
>  4. Find the Jupyter token using 

          podman logs --tail 3 <container id for the Jupyter container> 
>  5. Access the VPS hosted Jupyter session by entering 

         <Your VPS IP>:10000/lab<token from step 4>

## What the Deployment files do

These files will allow you to launch a Jupyter notebook instance with Pyspark and Tensorflow from your VPS and accessible is through a web browser. Notebooks created can be saved to persistent storage on the VPS and will last between Pods. There is a read only data file for accessing data from the VPS within the notebooks. The Jupyter container is preconfigured with a connector for accessing a Google Cloud Storage data bucket.  

## Hows Deployment works

 ### pvc.yaml
 
 pvc.yaml creates a 1gi persistent volume named `notebook`. This is used to store Jupyter notebook details between sessions, and if the pod crashes should allow the notebooks to be reloaded into a new instance of the pod. If you need to back up these notebooks, the default location is: `/var/lib/containers/storage/volumes/notebook-pvc/_data`

### k8s.yaml
  The k8s.yaml file loads two volume mounts and launches three containers. 
  
* Volume Mount 1: `./data`
    The first volume mount requires a `data` directory relatively located in the same directory as `k8s.yaml` If the `deployment` directory was copied                        from the repository the `placeholder_data` file can be replaced with any data desired in the Jupyter instance. This file is read only and cannot be altered from within the notebook. 

* Volume Mount 2:  `notebook`
 This is the volume created using pvc.yaml. 


