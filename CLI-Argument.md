The command line arguments have some properties used by Cliargs.NET to automate the parsing and the usage. 

# CLI Argument Properties 
Below are the list of the properties for each argument
## Name 
The name is mandatory for each argument, it is used as a key to retrieve the data from the Cliargs.NET Container. 
Specify the key when creating a new argument instance : 
```csharp 
CliArg.New("ArgWithoutValue"); // The argument name here is 'ArgWithoutValue'
CliArg.New<int>("ArgWithIntValue"); // The argument name here is 'ArgWithIntValue'
```

## Optional 
This property indicates whether the argument is optional or required. 
> By default all arguments are created as required.
To set an argument as optional or required, either you use the property setter or use the extension methods `AsRequired()` or `AsOptional()` during the argument instance creation. 

```csharp
// Setting the Argument Info property 
var usernameArg = new CliArg<string>(new CliArgsInfo("Username"));
usernameArg.Info.Optional = true; // or false even if is default. 

// Setting during the argument creation 
// Set it as optional
var usernameArg = CliArg.New<string>("Username")
                .AsOptional();

// Set it as required
usernameArg = CliArg.New<string>("Username")
                .AsRequired();
```

