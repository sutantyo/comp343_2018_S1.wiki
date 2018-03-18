## Reference

You can find PARI reference card here: http://math.mit.edu/~brubaker/PARI/PARIrefcard.pdf

## Notes

- List (or arrays) starts at 1, not 0
- Use `lift(Mod(a,b))` to extract a 

## Installation and Usage

If you are happy with Java or Python, then you can keep on using them. At the moment I can only think of one PARI function that (possibly) doesn't exist in Java/Python.

Nevertheless, I thought it would be good to put some notes on PARI:

**On Windows:**

You can write scripts and read them using the following command:
```
read("c:/folder name with spaces/myscript.gp")
```
Maybe a simpler option is to put all the scripts in the same folder as the executable and so you do not 
need to provide the full path. In fact you can just use
```
\r scriptname.gp
```
or
```
\r folder/scriptname.gp
```

The best thing to do is to add the directory containing PARI into your PATH so that you can call it from the folder containing your PARI scripts, e.g.
```
set PATH=%PATH%;C:\folder\with\pariexe
```
If you want to check what folder you are in, you can call system commands from within PARI using system, e.g. system("dir") or system("ls") in Windows/*nix respectively.

**On *nix (including mac):**

My recommendation is to install the command line version of PARI, so that you can call gp from anywhere. The best method to do in my opinion is to use your package manager (brew, yum, apt-get), search for PARI gp or something similar and install it. 

To call a script, the easiest would be to start gp from the folder containing your scripts, and then call
```
\r scriptname.gp
```

Alternatively, for Mac the PARI page has the binary that you can download and run (put it in your /usr/bin or /usr/local/bin folder and rename it to gp or something easy). You need to chmod it to be executable. Please note however, that this may not work for everyone. 

## Sample script

Here is a sample script that you can use to test. It is a simple (slow) script to print out the first N primes.

Notice that the function must be wrapped inside a curly bracket. The `local` function call ensures that the variables are locally scoped and won't mess with any global variables declared outside the function
```
{printprimes(N) =
local (count,p,answer);

answer = listcreate(N);
count = 1;
while(count <= N, 
        if(isprime(p), listput(answer,p);
                       count = count + 1);
        p = p + 1;
);
return(answer);
}    
```