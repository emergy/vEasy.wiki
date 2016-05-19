### How to use vEasy

#### Before Starting to Code
Download and extract vEasy to your system. You need to place vEasy to a location where your Perl script can find the vEasy packages. There are at least three ways to do this.

1. Extract vEasy to one of Perls directories defined at variable @INC. You can check the directories by running command "perl -V". 
```
@INC:
    /usr/local/lib64/perl5
    /usr/local/share/perl5
    /usr/lib64/perl5/vendor_perl
    /usr/share/perl5/vendor_perl
    /usr/lib64/perl5
    /usr/share/perl5
```
2. Extract vEasy to the same directory where your scripts are located.

3. Add the location of extracted vEasy to @INC in top of your script.
```
sub BEGIN{
	push @INC, "/data/lib";
}
```

#### Taking vEasy into use

vEasy is very simple to take into use. Just add following line in top of your script:

```use vEasy::Connect;```

After that create vEasy::Connect object:

```my $vim = vEasy::Connect->new("myvcenter.demo.local", "root", "vmware");```

#### vEasy Object Hierarchy

https://github.com/emergy/vEasy/blob/master/ObjectHierarchy.png

#### Creating Entity Objects

There are several ways how you can create vEasy entity objects. You can create the object by entity name, view or Managed Object Reference (see VMware vSphere SDK for Perl). 
```
my $cluster = vEasy::Cluster->new($vim, "Cluster01");
my $cluster = vEasy::Cluster->new($vim, $cluster_view);
my $cluster = vEasy::Cluster->new($vim, $cluster_moref); 
```
You can also directly use the vEasy::Connect object to get a every kind of vEasy object:
```
my $vm = $vim->getVirtualMachine("mydemoVM");
my $vm = $vim->getVirtualMachine($vm_view);
my $vm = $vim->getVirtualMachine($vm_moref);
```
Check the vEasy::Connect documentation how to create objects for other entity types.

#### Tasks

Several functions of vEasy objects return vEasy::Task object. It  represents an operation performed by vCenter  Server or ESXi host. A task is used to monitor potentially long running operations. When a vEasy::Task is returned by a function the task may still be running. So in some cases it important to check whether the task is completed. vEasy::Task comes with several handy functions to check this. 

* Waits task to complete (execution of the script will stop until the task is completed)
  ```
  $task->waitToComplete(<timeout in seconds>);
  ```

* Waits task to complete and checks if the outcome was successfull
  ```
  if( $task->completedOk() )
  {
	print "Success";
  }
  ```

* Waits task to complete and checks if the outcome was failure
  ```
  if( $task->completedFailed() )
  {
        print "Failure";
  }
  ```

####Fault Handling

VMware vSphere API errors are handled by throwing execeptions. vEasy automatically catches the execptions and they can be accesses with fault handling functions defined in vEasy::Connect and vEasy::Entity.
```
$vim->getAllFaults()
my $errormessage = $vim->getLatestFaultMessage();

my $fault = $vim->getLatestFault();
my $errormessage = $vim->getLatestFault()->getMessage();
my $errortype = $vim->getLatestFault()->getType();

$cluster->getAllFaults()
my $errormessage = $cluster->getLatestFaultMessage();

my $fault = $cluster->getLatestFault();
my $errormessage = $cluster->getLatestFault()->getMessage();
my $errortype = $cluster->getLatestFault()->getType();
```

When creating vEasy entity objects fails (creating the object returns 0) the faults go to the vEasy::Connect used at that creation attempt. 

When vEasy entity object's functions fail (return 0) the faults are found in that particular entity object. 

```
my $vim = vEasy::Connect->new($server, $username, $password);

if( $vim )
{
	print "Connected to server: $server\n";
	
	my $folder = vEasy::Folder->new($vim, $foldername);
	if( $folder )
	{
		print "Hello folder: ".$folder->name()."\n";
		
		my $cluster = $folder->createCluster("Cluster2");
		if( $cluster )
		{
			print "CLuster created and now deleted...\n";
			$cluster->remove();
		}
		else
		{
			print $folder->getLatestFault()->getMessage()."\n";
		}
	}
	else
	{
		print $vim->getLatestFault()->getType().": ".$vim->getLatestFault()->getMessage()."\n";
	}
}
else
{
	print "ERROR: Connection failed to server: $server\n";
}
```

####More Info
More examples are found from the here: [vEasy Examples](https://github.com/emergy/vEasy/tree/master/Examples)
