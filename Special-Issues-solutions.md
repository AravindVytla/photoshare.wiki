**Special ISSUE 1 - what happens when an instance stops running?**

To prevent the loss of data when we shut down, we can create our own AMI(image).

Right-click on your running EC2 instance, and go to image and templates, then click create image, give it a name and click create image.

![Screenshot (416)](https://user-images.githubusercontent.com/41795172/109658966-08b03b00-7b1c-11eb-8a57-7f22d5c01d72.png)

![Screenshot (417)](https://user-images.githubusercontent.com/41795172/109658970-0948d180-7b1c-11eb-8797-34f98c0c75fd.png)

![Screenshot (418)](https://user-images.githubusercontent.com/41795172/109658962-077f0e00-7b1c-11eb-90d4-fc7842223534.png)

![Screenshot (419)](https://user-images.githubusercontent.com/41795172/109659211-4dd46d00-7b1c-11eb-9db9-e174f3688f69.png)

![Screenshot (420)](https://user-images.githubusercontent.com/41795172/109659213-4e6d0380-7b1c-11eb-884b-2dae4591f536.png)

After a few minutes, your AMI will be ready to be used (status = "available") and you can see under images.

![Screenshot (422)](https://user-images.githubusercontent.com/41795172/109659224-4f9e3080-7b1c-11eb-9dd7-de5e8aba4c9d.png)

Click launch, after several minutes the image(AMI) will be successfully created.

![Screenshot (426)](https://user-images.githubusercontent.com/41795172/109660141-5ed1ae00-7b1d-11eb-865f-0b48d4f2b9fc.png)

Press "Launch" to configure a new EC2 case. This instance can be applied to a protection category that already exists. After a few minutes of setting up the case, we can now access it through the ssh terminal. Please log in and double-check. After a few minutes of establishing a new instance. We can use the ssh terminal to connect to that case. Let's log in and take a look.

**sudo service docker start**
And then, run the rails service directly,

**sudo docker run -it -p 3000:3000 aravindsaivytla/photoshare**
And let’s check to EC2-IP:3000. Yeah! It’s working! Now, you are free to turn off any EC2 instance if you like!.

**Uploading EC2 Instance to S3 bucket**

The S3 bucket should be generated in the same AWS Region as the EC2 case.
The "vmimport" IAM position must be generated with the trust-policy trust-policy trust-policy trust-policy trust-policy trust-policy trust-policy trust-policy trust-policy trust-
json, allowing the VM import service to take over the task.
To grant permissions, the "vmimport" IAM policy should now be attached to the IAM role.
Place the picture in an S3 bucket.

Run the AWS CLI command import-image from the client machine
Run the AWS CLI command describe-import-image-tasks to check the import task status
After the image is imported as an AMI, follow the instructions for Launching Your Instance from an AMI.

**Special ISSUE 2 - what happens when you reboot an instance and what can you do?**

Option - Use Elastic IP
Go to EC2 console, Press on the Elastic IPs.

And press Allocate elastic Ip addresses. Right-click on that address item, and select Associate elastic Ip address. So now the instance can be chosen to set up it with IP address.

The instance is now binded with a “static” IP address. This can stop/restart at any time without changing our public IP address.

![Screenshot (427)](https://user-images.githubusercontent.com/41795172/109697204-c6e6bb00-7b42-11eb-8a2d-4a832b06911c.png)
![Screenshot (428)](https://user-images.githubusercontent.com/41795172/109697209-c8b07e80-7b42-11eb-87b9-359dcb365ea2.png)
![Screenshot (429)](https://user-images.githubusercontent.com/41795172/109697213-c8b07e80-7b42-11eb-8fa6-4d9a3d266fe5.png)
![Screenshot (430)](https://user-images.githubusercontent.com/41795172/109697215-c9e1ab80-7b42-11eb-9f01-253b3869bf49.png)
![Screenshot (431)](https://user-images.githubusercontent.com/41795172/109697220-c9e1ab80-7b42-11eb-9257-fc6d4370429c.png)
![Screenshot (432)](https://user-images.githubusercontent.com/41795172/109697223-ca7a4200-7b42-11eb-91e2-4e8cabaa25fa.png)
![Screenshot (433)](https://user-images.githubusercontent.com/41795172/109697226-cb12d880-7b42-11eb-8716-b226ca6d4901.png)
![Screenshot (434)](https://user-images.githubusercontent.com/41795172/109697229-cb12d880-7b42-11eb-96cd-d6a62f384cfa.png)




