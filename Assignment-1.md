Q1: Virtualization
1. Download and install Virtual Box.
2. Download the Ubuntu VM from osboxes.org (https://www.osboxes.org/) a.Image: Ubuntu 23.10 Mantic Minotaur b.Type: VirtualBox (VDI) 64bit
3. Import the Ubuntu VM in the virtual box by creating a new VM.
![IMG-20231227-WA0044](https://github.com/easasulthan/My_React_app/assets/153167327/c1ca815e-568e-4341-aa63-c3258ccdf006)
4. login screen of the Ubuntu OS.
![IMG-20231227-WA0040](https://github.com/easasulthan/My_React_app/assets/153167327/de0d925f-dc9c-475b-9466-b89336fed115)

Q2: Git + GitHub
1. Install Git in the Ubuntu VM and git version installed.
![IMG-20231227-WA0062](https://github.com/easasulthan/My_React_app/assets/153167327/95663244-677e-45f5-9e10-c9cfa5903479)
2. Create GitHub account with personal mail ID.
![Screenshot (11)](https://github.com/easasulthan/My_React_app/assets/153167327/965f573f-36ca-4683-b246-7cbf8d39a7d5)
3. Create a remote repo in Github account with the name as register_number.
![IMG-20231227-WA0060](https://github.com/easasulthan/My_React_app/assets/153167327/5fc45813-42d3-4347-93bf-5dcf35fc9bd8)
4. Create a file with in the format register_number.txt:
![IMG-20231227-WA0058](https://github.com/easasulthan/My_React_app/assets/153167327/76113e75-15cc-4428-9e3c-68296a7d6156)
5. Add the file to the staging area.
![IMG-20231227-WA0062](https://github.com/easasulthan/My_React_app/assets/153167327/0ce2706b-5e0e-46e9-b7d1-4bce57e89262)
6. Commit the file to the repo.
![IMG-20231227-WA0063](https://github.com/easasulthan/My_React_app/assets/153167327/abce33d8-fee9-418a-a668-cd06d61fd1b3)
7. Push the file to the remote repo.
![IMG-20231227-WA0061](https://github.com/easasulthan/My_React_app/assets/153167327/7e52bfc6-7844-4dcf-ad3f-507ba66af00e)

Q3: Jenkins
1. Download and install Jenkins in the Ubuntu VM
![IMG-20231227-WA0039](https://github.com/easasulthan/My_React_app/assets/153167327/2b438a89-0907-43c7-b69b-d74889ed9960)
2. Configure Jenkins with the user name of your register number and take the screenshot of the homepage
![IMG-20231227-WA0041](https://github.com/easasulthan/My_React_app/assets/153167327/db7580dc-8145-4a31-bffb-c58d3c64b659)
3. Create a freestyle project with the name of REGISTER_NUMBER_CI_JOB to display your register number using echo command
![IMG-20231227-WA0043](https://github.com/easasulthan/My_React_app/assets/153167327/5fa921fe-0e02-415f-b15f-814c4db80c0f)

Q4: Create react app
1. Create a basic react app
2. Edit the app to display the below mentioned details
![Screenshot 2023-12-26 133017](https://github.com/easasulthan/My_React_app/assets/153167327/a13f2fcf-2782-4882-b593-1493f0239236)
3. Test the app locally
![Screenshot 2023-12-26 132909](https://github.com/easasulthan/My_React_app/assets/153167327/82505419-0bac-4635-9a24-c0a6a50838b1)
4. Deploy the same app in Github Pages
![Screenshot 2023-12-26 140303](https://github.com/easasulthan/My_React_app/assets/153167327/27ffb4eb-7767-4e91-b0b0-d5a880f91dc8)
Q5: Deploy the app in Github Pages via Jenkins
1. Create a new freestyle job in Jenkins with the name of REGISTER_NUMBER_REACT_JOB


