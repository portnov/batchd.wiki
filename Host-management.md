batchd supports simple host management for several kinds of virtual hosts:

* LibVirt-supported VMs (KVM, QEMU, Xen, Virtuozzo, VMWare ESX, LXC, BHyve and more);
* Docker containers;
* AWS EC2 instances.

batchd can automatically start such hosts when there are jobs to be executed on
them, and automatically stop hosts when there is no need for them. 

Hosts are controlled by special optional components, that are separated into different cabal packages: `batchd-libvirt`, `batchd-docker`, `batchd-amazonka`.

If the host is a virtual machine of supported type, and you want batchd to manage it, you need to:

1. Describe host controller settings; they should be located under `controllers` directory.

Example config for AWS EC2 controller (for example, `~/.config/batchd/controllers/amazon.yaml`):

    driver: awsec2 # indicate that this is AWS EC2 config
    enable_start_stop: true # Set to false if you do not want to automatically start and stop these instances
    credentials:
      path: /home/user/.aws/credentials
      profile: batchd
      # Or you can directly specify keys:
      #access_key: access_key = AXXXXXXXXXXX
      #secret_key = XXXXXXXXXXXXXXXXXXXXXXXXXXX
    region: Virginia

Example config file for Docker (for example, `~/.config/batchd/controllers/docker.yaml`):

    driver: docker
    enable_start_stop: true # Set to false if you do not want to automatically start and stop these containers
    unix_socket: /var/run/docker.sock # This is required for default docker installation on local host
    # Or you can specify docker API URL:
    #base_url: http://127.0.0.1:2375

Example config file for LibVirt (for example, `~/.config/batchd/controllers/libvirt.yaml`):

    driver: libvirt
    enable_start_stop: true # Set to false if you do not want to automatically start and stop these VMs
    connection_string: qemu:///system

You can have several controller configs for each type, for example if you want to manage VMs both on local host and on a remote host.

2. Specify controller name in host config file.

Example config (`~/.config/batchd/controllers/aws1.yaml`):

    name: aws1
    host_name: xxx.ec2.amazonaws.com
    controller: amazon # This says that batchd should look into amazon.yaml
    controller_id: i-XXXXXXXXXXXXXXX # This is an ID by which this host is known to the controller;
                                     # for example, Amazon's instance ID
    port: 22
    user_name: ubuntu
    public_key: /home/user/.ssh/key.pub
    private_key: /home/user/.ssh/key.pem
    input_directory: /data
    output_directory: /data
    shutdown_timeout: 300 # Only shutdown the host if it is not used for 300 seconds

