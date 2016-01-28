# Introduction

When developing software, each and every one of us has some preference. Especially at the level of master students, we tend to come from different universities, companies and backgrounds, and if this complication is already visible by the choice of language to write a piece of software, it becomes even worse when dealing with the number of frameworks, libraries, packages, dependencies around them. For this reason it is often helpful to work in a _controlled_ environment, such as a virtual machine.

## Virtual Machines

Virtual machines are simply an instance of an operating system inside another operating system. I know, it sounds very recursive, but to put it in a simple way: If you are working with a windows computer and you need a UNIX environment, thanks to todays multicore processors and abundance of RAM, you can easily spawn an instance of Ubuntu in a "separate window". Now, imagine you code with Ubuntu 14.04 and a certain set of dependencies on your virtual environment. How could you port this to everyone else that needs to code the same application?

The best solution to this problem is [Vagrant](https://www.vagrantup.com). Vagrant offers the possibility to define a common ground for coding, or else: a prepackaged environment where you know your code will work! Say goodbye to the:  
> But it worked on my computer

While other solutions like [VMWare](http://www.vmware.com), [KVM](http://www.linux-kvm.org), [VirtualBox](https://www.virtualbox.org) and many others exist (and, actually, Vagrant makes use of either VirtualBox or VMWare), they usually add too much overhead to what the scope of having a virtual machine for development really is. What is that overhead you ask? Well, if you were to install Ubuntu 14.04 in VMWare, you will most likely install the desktop version, which comes with a lot of GUI packages which you don't really need. Also, it would be awkward to write code and share it between instances, you'd have to ssh into Ubuntu to run your script... That's why Vagrant is a better solution! It offers you the possibility to ssh into the machine with one command (don't even need to know its IP address!), expose the VM's ports to the IP of your machine, have a shared folder between the VM and your OS.   
Last but not least: you can share the Vagrant configuration file (so you don't actually have to pass around 10GB of virtual machine every time) and it's easy to set up a new machine with the same dependencies as the ones you used when developing.


Awesome, right? Well... It get's even better!

## Docker
Sure! Having a shared Virtual Machine amongst developers is nice and all... But my program only needs perl to run (and maybe some other standard library that I can apt-get in Debian), so why would I bother going through all this process?  
Well... How to say _no_ to that? Simple: we don't say it!
BUT, what when you finish your development? How can you make sure that your software will still be usable by others in a simple install&run fashion? Well, as long as you provide one service, like a script that takes some input and delivers an output and all your dependencies are easily downloadable and installable: use [Docker](https://www.docker.com).   
Imagine Docker like something that puts itself at the bottommost layer of your Operating System: it makes use of all the standard libraries in UNIX and builds on top of that the various dependencies that your piece of software needs to run. Careful though: Docker should not be used to have a machine that runs a node instance, a mongo database and on top of that a print server. Docker instances should be kept **as small as possible** and run only your script. If your script is run once, the docker image should die after the script terminates. It really wraps your software and follows its lifecycle, but it gives the advantage to other users to simply run your script without worrying about dependencies and such.
But what if you need a mongo instance for your software to work, you ask? Well, then you need two docker containers! It is pretty easy to make containers _talk_ between one another.
Now, to give you an understandable example with what I like most (food): imagine your software like the ingredients of a Tortilla Wrap. Docker is the Tortilla itself: it keeps everything together and gives you a way to ship it to your customers. Additionally: would you ever put together the ingredients for a sweet tortilla with a salty one? Right, I don't think so either!