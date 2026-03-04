,   #_
  ~\_  ####_         Amazon Linux 2023
 ~~  \_#####\
 ~~   \###|
 ~~   /   |–-->      https://aws.amazon.com/linux/amazon-linux-2023
  ~~~.__/
     _/m/
[ec2-user@ip-10-0-22-124 ~]$

$ chmod 400 "novdemo.pem"

$ ssh -i "novdemo.pem" ec2-user@ec2-3-135-244-136.us-east-2.compute.amazonaws.com
The authenticity of host 'ec2-3-135-244-136.us-east-2.compute.amazonaws.com (3.135.244.136)' can't be established.
ED25519 key fingerprint is SHA256:z99ThemmtFCauuKlcndAs4Q/cCC1mCdrZQVuPIu0Gwk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'ec2-3-135-244-136.us-east-2.compute.amazonaws.com' (ED25519) to the list of known hosts.
