## Run below command to install Packer plugin
packer plugins install github.com/hashicorp/amazon
## Run below command to Verify
pcker plugin installed    

## expected output
/Users/nyeinhsuwai/.config/packer/plugins/github.com/hashicorp/amazon/packer-plugin-amazon_v1.8.4_x5.0_darwin_arm64

## build the packer image
packer build -var-file="variables.pkrvars.hcl" .

## output sample
amazon-ebs.ubuntu-image: output will be in this color.

==> amazon-ebs.ubuntu-image: Prevalidating any provided VPC information
==> amazon-ebs.ubuntu-image: Prevalidating AMI Name: hc-ubuntu-no-ssm-agent-1796168288
==> amazon-ebs.ubuntu-image: Found Image ID: ami-013e55b262a9651ad
==> amazon-ebs.ubuntu-image: Creating temporary keypair: packer_6b0f5a60-3db9-1547-1c19-81a254b94631
==> amazon-ebs.ubuntu-image: Creating temporary security group for this instance: packer_6b0f5a64-91c0-b293-a13f-f1a398fa9246
==> amazon-ebs.ubuntu-image: Authorizing access to port 22 from [0.0.0.0/0] in the temporary security groups...
==> amazon-ebs.ubuntu-image: Launching a source AWS instance...
==> amazon-ebs.ubuntu-image: Instance ID: i-0c4588b8467108620
==> amazon-ebs.ubuntu-image: Waiting for instance (i-0c4588b8467108620) to become ready...
==> amazon-ebs.ubuntu-image: Using SSH communicator to connect: 13.250.35.12
==> amazon-ebs.ubuntu-image: Waiting for SSH to become available...
==> amazon-ebs.ubuntu-image: Connected to SSH!
==> amazon-ebs.ubuntu-image: Provisioning with shell script: /var/folders/9x/frbkb4yd5jx6tlc2n73y6vrw0000gn/T/packer-shell3804867158
==> amazon-ebs.ubuntu-image: 2026-12-01T23:38:55Z INFO Waiting for "snap.amazon-ssm-agent.amazon-ssm-agent.service" to stop.
==> amazon-ebs.ubuntu-image: amazon-ssm-agent removed (snap data snapshot saved)
==> amazon-ebs.ubuntu-image: Stopping the source instance...
==> amazon-ebs.ubuntu-image: Stopping instance
==> amazon-ebs.ubuntu-image: Waiting for the instance to stop...
==> amazon-ebs.ubuntu-image: Creating AMI hc-ubuntu-no-ssm-agent-1796168288 from instance i-0c4588b8467108620
==> amazon-ebs.ubuntu-image: Attaching run tags to AMI...
==> amazon-ebs.ubuntu-image: AMI: ami-08ecdec027078f69b
==> amazon-ebs.ubuntu-image: Waiting for AMI to become ready...
==> amazon-ebs.ubuntu-image: Skipping Enable AMI deprecation...
==> amazon-ebs.ubuntu-image: Skipping Enable AMI deregistration protection...
==> amazon-ebs.ubuntu-image: Adding tags to AMI (ami-08ecdec027078f69b)...
==> amazon-ebs.ubuntu-image: Tagging snapshot: snap-050b55bafbfdb9f11
==> amazon-ebs.ubuntu-image: Creating AMI tags
==> amazon-ebs.ubuntu-image: Adding tag: "Name": "hc-ubuntu-no-ssm-agent"
==> amazon-ebs.ubuntu-image: Creating snapshot tags
==> amazon-ebs.ubuntu-image: Terminating the source AWS instance...
==> amazon-ebs.ubuntu-image: Cleaning up any extra volumes...
==> amazon-ebs.ubuntu-image: No volumes to clean up, skipping
==> amazon-ebs.ubuntu-image: Deleting temporary security group...
==> amazon-ebs.ubuntu-image: Deleting temporary keypair...
Build 'amazon-ebs.ubuntu-image' finished after 4 minutes 13 seconds.

==> Wait completed after 4 minutes 13 seconds

==> Builds finished. The artifacts of successful builds are:
--> amazon-ebs.ubuntu-image: AMIs were created:
ap-southeast-1: ami-08ecdec027078f69b