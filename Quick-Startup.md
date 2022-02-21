In order to start using Cliargs.NET successfully, there are some steps to follow:

## 1. Create a Setup class
The Setup class is the main class hosting the configuration of the Cliargs.NET, this class must have the method `Configure` implemented. 
All arguments must be declared in this method, so Cliargs will now exactly what arguments to look for, the type of each argument, the category (Required, optional...). 
Also for each argument there are a set of other options to be set during the argument initialization. 

## 2. Initialize the AppCliArgs instance.
The AppCliArgs is the main instance that host the CLI arguments with their values. It also analyze, parse and validate the data entered by the user. 
> During the initialization process some exceptions may be thrown in case of missing non-optional arguments, or when a wrong value has been typed.

## 3. Manage Exceptions
Currently, there are some known exceptions that might be handled after the initialization, such us checking if the user request to see the help section, or if there were a validation errors on the user input. 
Other kind of exceptions might be a thrown `CliArgsException`, in this case, a clear message is set, or even, an inner exception is attached to the thrown exception. 

## 4. Start using the command line interface arguments values.
Once the initialization and exceptions management are completed, you can start retrieving the values using the `AppCliArgs.GetValue` Method. 
All the required arguments should be there, except the optional arguments, where a quick check for existence is recommended using the method `AppCliArgs.IsSet`.  