the CMU link, it's a C language coding standard for safety.

The CERT coding standard is for C language & support by Coverity

We may use Synopsys Coverity in the future. 

[Synopsys](https://www.synopsys.com/content/dam/synopsys/sig-assets/datasheets/sei-cert-c-coding-standard.pdf)  
[Wiki](https://en.wikipedia.org/wiki/CERT_C_Coding_Standard)  
[CMU](https://wiki.sei.cmu.edu/confluence/display/c/)  

# AStyle 3.0

```
# --recursive or -r or -R
$ astyle -A1 -xV -S -K -xW -w -Y -M40 -p -xg -k3 -W3 --convert-tabs -xL -n --lineend=linux
   or
$ astyle -A3 ...
```