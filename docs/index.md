# Steps to login into server's jupyter lab

## Commands

* For Linux users: `ssh <username>@192.168.75.131`
* Windows users: Download Putty software and in the terminal write
 
	`ssh <username>@192.168.75.131`

*  Verify your resource quotas using the following command:

	`kubectl get resourcequotas`

* Before applying pod, please verify pre-existing pods and services	
	`kubectl get pods,services`

* If pod or services are running, delete pods or services before running your new pod 

	`kubectl delete pod pod-name`

	`kubectl delete service service-name`

* Open .yaml format file and verify your framework image name, resources and username. If not, please change it.

* Once the .yaml file is validated, apply file using following command:

	`kubectl apply -f pod.yaml`



* After applying pod file, check pod-name and service-name

	`kubectl get pods,services`

* To run the container, use command to run bash in interactive manner:

	`kubectl exec -it my-pod --bash`

* Execute jupyter lab:

	`jupyter lab`

* Once jupyter lab is launced, copy 5 digit nodeport and paste it with ip address in browser
`192.168.75.131:nodeport`

* Paste the token generated while running jupyter lab

