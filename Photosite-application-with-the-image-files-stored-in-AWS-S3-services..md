* The SQL-Lite database should contain all of the required data for the photosite application. Configure the rails program and check that it is successfully connected to the database.
* Now, Images will be stored on Amazon S3 and accessed through an Object URL.
* The following are the steps to hosting the images on S3:

**i) Create S3 Bucket**

Click Create Bucket, enter the name of the bucket and choose Region: US Standard

![bucket creation](https://user-images.githubusercontent.com/41795172/109625627-66c92800-7af4-11eb-8ba4-b1a1f1acd8c0.png)

**ii) Upload folder images to the S3 Bucket**

Once created, click on the bucket name in the list on the left and add the folder then click Upload.

![images upload ](https://user-images.githubusercontent.com/41795172/109625648-6c267280-7af4-11eb-8d95-2158d3143bdd.png)

**iii) Public access to images**

Make all the uploaded folder to the public by clicking on permissions —> Deselect Block all public access and return to overview select folder and then click on Actions and select Make public option. By this, all the images in the folder made public.

![permission](https://user-images.githubusercontent.com/41795172/109625859-adb71d80-7af4-11eb-91d8-82d528994528.png)

![permission](https://user-images.githubusercontent.com/41795172/109625864-ae4fb400-7af4-11eb-940e-7c6f66150214.png)

![permission](https://user-images.githubusercontent.com/41795172/109625866-aee84a80-7af4-11eb-8e1c-c778dcd1cfb8.png)

**iv) We can access S3 uploaded images using the object URL as shown below. So we can use these in our project.**

![object url](https://user-images.githubusercontent.com/41795172/109625868-b0197780-7af4-11eb-97c1-47a2fb1916cc.png)










