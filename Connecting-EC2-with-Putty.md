Now, in order to connect EC2 with putty, 

we're using Puttygen which converts photokey.pem (permission file) into photoputty (putty private key file)

The following are the steps,

![Screenshot (391)](https://user-images.githubusercontent.com/41795172/109646578-3e015c80-7b0d-11eb-8b85-abb55607f1c4.png)
![Screenshot (392)](https://user-images.githubusercontent.com/41795172/109646587-3e99f300-7b0d-11eb-934b-48c654f855c5.png)
![Screenshot (393)](https://user-images.githubusercontent.com/41795172/109646590-3f328980-7b0d-11eb-9f34-8628b751d8b0.png)
![Screenshot (394)](https://user-images.githubusercontent.com/41795172/109646571-3c379900-7b0d-11eb-807f-fa18fc5fdcbb.png)
![Screenshot (395)](https://user-images.githubusercontent.com/41795172/109646574-3cd02f80-7b0d-11eb-93a8-66aa6a8189c6.png)  

* Now, we should open Putty and go to SSH, then to Auth and browse the photoputty (putty private key file). 
* After that go to session and paste the instance Public IPv4 DNS address in the Host Name, then click open.

![Screenshot (397)](https://user-images.githubusercontent.com/41795172/109647632-62aa0400-7b0e-11eb-973f-11dc64490082.png)
![Screenshot (398)](https://user-images.githubusercontent.com/41795172/109647635-63429a80-7b0e-11eb-87a0-7f8567d83f15.png)
![Screenshot (399)](https://user-images.githubusercontent.com/41795172/109647638-6473c780-7b0e-11eb-89d7-7a8b72ba28ea.png)
![Screenshot (400)](https://user-images.githubusercontent.com/41795172/109647646-650c5e00-7b0e-11eb-98d6-b9c73fdb4378.png)

Then Login screen will appear. 

![Screenshot (401)](https://user-images.githubusercontent.com/41795172/109647650-65a4f480-7b0e-11eb-967e-f342e84c94b9.png)