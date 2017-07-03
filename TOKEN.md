Injecting the value of the token into the code can be somewhat tricky. You might be tempted to hardcode it, but this prohibits you from sharing the code. This is not an issue being our project/repo private. Nonetheless, a better practice is to use an environment variable. 

## Environment Variables
Environment variables are a set of variables present in your terminal session that are accessible to all processes running in that session. To get a list of the current environment variables, type the following on your terminal:
```
$ env
TERM_SESSION_ID=w0t0p0:D2F18946-1172-4AB5-B1D3-32E87EE63919
SSH_AUTH_SOCK=/private/tmp/com.apple.launchd.ImiYnSeBLn/Listeners
PWD=/Users/jaimealmeida
SHELL=/bin/zsh
...
```

### Setting Variable
You can add a variable by doing:            
` export PLUMETOKEN="..." `

### Retrieving Variable from Scala
We would be able to access PLUMETOKEN from our Scala code with something like:
``` scala
  lazy val token:Option[String] = sys.env.get("PLUMETOKEN") orElse {
    println("No token found. Check how to set it up at https://github.com/zipfian/cartesianproduct2/wiki/TOKEN")
    None
  }
```