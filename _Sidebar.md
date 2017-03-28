## Introduction

## 0. Connectivity, tools & infrastructure readiness

### 0.1 Dual System

### 0.2 Ubuntu Server build shadowsocks-libev from source code

### 0.3 Configure shadowsocks client

## 1. Get Chromium OS code and start building

### 1.1 Setup the development environment 

### 1.2 Set board=x86-generic and start building all packages

### 1.3 Build a test image 
	
### 1.4 Convert the image to kvm virtual machine images and run it on local machine

### 1.5 Setup SSH access to test image (from host to vm)

## 2. Able to run "Flint OS" on kvm

### 2.1 Identify the relevant package that is responsible for the boot animation

### 2.2 Create a new local branch of your changes

### 2.3 Utilise cros_workon to modify the package and replace the images

### 2.4 Utilise cros_deploy to deploy your modified package to the running vm

## Links