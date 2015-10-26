Commix, is able to **detect** and **exploit** the following command injection types:

### 1. Results-based command injections.
In results-based command injection attacks the attacker can directly infer the result of the injected command through the response of the web application. We divide results-based command injection attacks into the following two techniques.

#### 1.1 Classic results-based command injection.
The classic results-based technique is the simplest and most common command injection attack. More specifically, the attacker makes use of several common operators, which either concatenate the initial genuine commands with the injected ones or exclude the initial genuine commands executing only the injected ones.

##### 1.1.2 Shellshock.
The popular `Shellshock` bug which was discovered in a tool known as [Bash](https://en.wikipedia.org/wiki/Bash_%28Unix_shell%29) that is widely used by the Unix operating system and many of its variants, including Linux open source software and Apple's OSX. [[1](http://www.troyhunt.com/2014/09/everything-you-need-to-know-about.html)]
##### 1.1.3 ICMP exfiltration.
The ICMP exfiltration technique exfiltrate data using the ping utility.
[[1](http://blog.ring-zer0.com/2014/02/data-exfiltration-on-linux.html)][[2](http://blog.curesec.com/article/blog/23.html)]

#### 1.2 Dynamic code evaluation technique (aka eval-based technique).
Command injections through dynamic code evaluation take place when the vulnerable application uses the eval() function, which is used to dynamically execute code that is passed (to the eval() function) at runtime. Thus, the dynamic code evaluation can also characterized as "executing code, which executes code", since the eval() function is used to interpret a given string as code. Note that the eval() function is provided by many interpreted languages such as Java, Javascript, Python, Perl, PHP and Ruby.

### 2. Blind Command Injections.
The main difference between results-based command injection attacks and blind command injection attacks lies to the way that the data is retrieved after the execution of the injected shell command. More specifically, we have observed that there are cases where an application, after the execution of the injected command does not return any result back to the attacker. In these cases, the attacker can indirectly infer the output of theinjected command using the following two techniques.We divide blind command injection attacks into two different techniques: Time-based (Blind) and File-based (Semiblind). In the following, we elaborate on these two techniques using code examples, in order to gain a better understanding of blind command injections, since these (i.e., blind command injections) have not been analyzed in the literature as extensively as results-based.

#### 2.1 Time-based technique (Blind).
Through this technique, an attacker injects and executes commands that introduce time delay. By measuring the time it took the application to respond, the attacker is able to identify if the command executed successfully or failed. Note that the function in Bash shell that can introduce time delays is sleep. Thus, by observing time delays the attacker is capable of deducing the result of the injected command.

#### 2.2 File-based technique (Semiblind).
The rationale behind this technique is based on a very simple logic: when the attacker is not able to observe the results of the execution of an injected command, then he/she can write them to a file, which is accessible to the attacker. This command injection technique follows exactly the same methodology as the Classic results-based technique with the main difference that, after the execution of the injected command, an output redirection is performed using the `>` operator, in order to save the output of the command to a text file. Due to the logic of this technique, the file-based can be also classified as `semiblind` command injection technique, as the random text file containing the results of the desired shell command execution is visible to everyone.

##### 2.2.1 Tempfile-based technique (Semiblind).
An essential prerequisite to achieve this, is that the root directory on the web server (i.e., `/var/www/`) should be writable by the user that is running the web server (i.e. `www-data`). In case the root directory of the web server is not writable, an alternative solution for the attacker is to use temporary directories, such as `/tmp` or `/var/tmp` to store in a text file the output of the injected command. The limitation in this solution is that the attacker cannot read files located in these temporary directories through the web application, due to his/her limited privileges. To bypass this limitation, the attacker can apply the time-based command injection technique to read the contents of the text file. For example, the attacker can use the following HTTP GET request, in order to store the output of `whoami` command to a random file (i.e `/tmp/UvlLSE5S.txt`) and subsequently how many characters there are in this file.