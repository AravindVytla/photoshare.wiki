**To launch the EC2 instance**

Open the Amazon EC2 console https://console.aws.amazon.com/ec2/.
Choose the Launch Instance.

![Screenshot (379)](https://user-images.githubusercontent.com/41795172/109643198-be718e80-7b08-11eb-96b5-0fb5e51a23b8.png)

STEP 1: Choose an Amazon Machine Image (AMI), now find the Ubuntu Server 20.04 LTS (HVM), SSD Volume Type, and click Select.

![Screenshot (380)](https://user-images.githubusercontent.com/41795172/109643181-bade0780-7b08-11eb-9026-6280ecf66c92.png)

STEP 2: Choose Instance Type t2.micro, and the next step is to Configure Instance Details.

![Screenshot (381)](https://user-images.githubusercontent.com/41795172/109643189-bca7cb00-7b08-11eb-9b79-77a5b8241ed4.png)

STEP 3: To Configure the Instance Details and Click on Next: Add Storage

![Screenshot (382)](https://user-images.githubusercontent.com/41795172/109643191-bca7cb00-7b08-11eb-8f48-f5bdb78e3baa.png)

STEP 4: Increase the size of the disk, if the project requires it.

![Screenshot (383)](https://user-images.githubusercontent.com/41795172/109643193-bdd8f800-7b08-11eb-98c9-c62dc5a63124.png)

STEP 5: Choose Next and Add Tags.

![Screenshot (384)](https://user-images.githubusercontent.com/41795172/109643699-756e0a00-7b09-11eb-8ebd-7cf8ae28061f.png)

STEP 6: Choose Next and Configure Security Group.

![Screenshot (385)](https://user-images.githubusercontent.com/41795172/109643705-769f3700-7b09-11eb-88ae-e3737b0a30c1.png)

STEP 7: Choose Launch.

![Screenshot (386)](https://user-images.githubusercontent.com/41795172/109643709-7737cd80-7b09-11eb-83de-e0f677b18e6d.png)

STEP 8: Create a new key pair and download it.

![Screenshot (387)](https://user-images.githubusercontent.com/41795172/109643710-77d06400-7b09-11eb-8e87-217e97b073ee.png)

STEP 9: Then choose the Launch Instances.

![Screenshot (388)](https://user-images.githubusercontent.com/41795172/109643711-7868fa80-7b09-11eb-826c-407f3fe758ff.png)

STEP 10: View Instances.

![Screenshot (389)](https://user-images.githubusercontent.com/41795172/109643713-79019100-7b09-11eb-97bf-49ec0c6c0363.png)

STEP 11: This will be redirected to instances and the instance will be running as shown below


![Screenshot (390)](https://user-images.githubusercontent.com/41795172/109643715-799a2780-7b09-11eb-938e-ac1d221c510e.png)

Now, in order to open the Ubuntu terminal, 

we're using Puttygen which converts photokey.pem (permission file) into photoputty (putty private key file)

The following are the steps,

![Screenshot (391)](https://user-images.githubusercontent.com/41795172/109646578-3e015c80-7b0d-11eb-8b85-abb55607f1c4.png)
![Screenshot (392)](https://user-images.githubusercontent.com/41795172/109646587-3e99f300-7b0d-11eb-934b-48c654f855c5.png)
![Screenshot (393)](https://user-images.githubusercontent.com/41795172/109646590-3f328980-7b0d-11eb-9f34-8628b751d8b0.png)
![Screenshot (394)](https://user-images.githubusercontent.com/41795172/109646571-3c379900-7b0d-11eb-807f-fa18fc5fdcbb.png)
![Screenshot (395)](https://user-images.githubusercontent.com/41795172/109646574-3cd02f80-7b0d-11eb-93a8-66aa6a8189c6.png)  

Now, we should open Putty and go to SSH, then to Auth and browse the photoputty (putty private key file). After that go to session and paste the instance Public IPv4 DNS address in the Host Name, then click open.

![Screenshot (397)](https://user-images.githubusercontent.com/41795172/109647632-62aa0400-7b0e-11eb-973f-11dc64490082.png)
![Screenshot (398)](https://user-images.githubusercontent.com/41795172/109647635-63429a80-7b0e-11eb-87a0-7f8567d83f15.png)
![Screenshot (399)](https://user-images.githubusercontent.com/41795172/109647638-6473c780-7b0e-11eb-89d7-7a8b72ba28ea.png)
![Screenshot (400)](https://user-images.githubusercontent.com/41795172/109647646-650c5e00-7b0e-11eb-98d6-b9c73fdb4378.png)

Then Login screen will appear. 

![Screenshot (401)](https://user-images.githubusercontent.com/41795172/109647650-65a4f480-7b0e-11eb-967e-f342e84c94b9.png)


