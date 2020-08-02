# Jenkins

## Name: Praneeth Thota

### Aim: Installed Jenkins and created some jobs.

Jenkins is CI/CD tool where we can build, run and tests the jobs we have created or integrated through the Source Code Management (SCM) tools like GitHub.
In this wiki page, I am attaching my work that I have learned this week on Jenkins through some screenshots.

### Procedure
I have created a master node and one slave node by name TestCentOS on my machine.
![](https://github.com/Praneeththota30/Learning/blob/master/Documentation/Screenshot%20(91).png)

After that, I have created a sample job by name Testjob01 that the Jenkins can build and run where I gave constraints to discard the old builds and to keep only the latest 3 builds and also gave constraints to 5 seconds as the build time which is called as _QuietPeriod_.
![](https://github.com/Praneeththota30/Learning/blob/master/Documentation/Screenshot%20(90).png)

After that I have created a project named CI and integrated the SCM tool Github repository with Jenkins and to poll SCM, where it polls or checks the files or repository in the Jenkins folder with the original central repository pf the GitHub periodically(where I have given to poll for every 1 minute), whether there is a new commit has been done or not.

This is the Source Code Management access where we have to give our github repository details.
![](https://github.com/Praneeththota30/Learning/blob/master/Documentation/Screenshot%20(84).png)

This is to trigger the SCM poll for every single minute.
![](https://github.com/Praneeththota30/Learning/blob/master/Documentation/Screenshot%20(87).png)

This is the repository or workspace in the JENKINS folder.
![](https://github.com/Praneeththota30/Learning/blob/master/Documentation/Screenshot%20(89).png)

This is the  Console output after building the Project
![](https://github.com/Praneeththota30/Learning/blob/master/Documentation/Screenshot%20(88).png)

### Overview:
Thus, I have gained knowledge on how to use Jenkins and to continuously Integrate the projects from Github
Keywords: SCM POLL, CronServer Replacement, Executors, QuietPeriod, Job Configuration etc.




