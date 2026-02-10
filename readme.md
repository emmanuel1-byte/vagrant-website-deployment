# My DevOps Journey Starts Here!

Hey there! Welcome to my first step into the DevOps world. I'm kicking things off with Vagrant because, let's be honest, breaking my actual machine while learning sounds like a terrible idea...

## What's This All About?

This is me learning to automate stuff! I'm using Vagrant to spin up a local Ubuntu VM and automatically deploy a website using Apache. No manual clicking around just pure automation magic. 

## What You'll Get

When you run this bad boy, you'll have:
- An Ubuntu 24.04 VM running locally
- Apache web server installed and configured
- A beautiful "Eco Lume" website template deployed automatically
- All accessible from your browser at `http://192.168.56.11`

## Prerequisites

You'll need:
- [Vagrant](https://www.vagrantup.com/downloads) installed
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads) installed
- A cup of coffee (optional but recommended)

## Let's Do This!

1. **Clone this repo:**
   ```bash
   git clone https://github.com/emmanuel1-byte/vagrant-website-deployment.git
   cd vagrant-website-deployment
   ```

2. **Fire it up:**
   ```bash
   vagrant up
   ```

3. **Grab some coffee** while Vagrant does its thing (first time takes a few minutes)

4. **Check it out** in your browser:
   ```
   http://192.168.56.11
   ```

5. **Celebrate!** You just automated a web server deployment!

## Useful Commands

```bash
vagrant up        # Start the VM
vagrant halt      # Stop the VM
vagrant destroy   # Nuke everything (start fresh)
vagrant ssh       # SSH into the VM
vagrant reload    # Restart the VM
```

## What's Happening Behind the Scenes?

The Vagrantfile is doing some cool stuff:
- Spins up an Ubuntu 24.04 box
- Allocates 2GB RAM and 2 CPUs
- Sets up networking so you can access it at `192.168.56.11`
- Runs a provisioning script that:
  - Installs Apache, wget, and unzip
  - Downloads a website template
  - Deploys it to Apache
  - Starts the web server

## Next Steps in My DevOps Journey

- [ ] Try different provisioning tools (Ansible? Docker?)
- [ ] Deploy a more complex application
- [ ] Learn about CI/CD pipelines
- [ ] Maybe break fewer things (probably not)

## Notes to Future Me

Remember: `vagrant destroy` is your friend when things go sideways. And they will. That's the fun part! 

---

**Status:** Learning in progress 
**Things broken:** Only test VMs (so far)
