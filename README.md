# Generate random passwords

```
$ mkpasswd -h

usage: mkpasswd [options] [num]
  where argeuments are:
    -2        (Enable had alternation)
    -1        (Ignore had alternation (default))
    -l #      (length of password, default = 8 )
    -d #      (min # of digits, default = 1 )
    -c #      (min # of lowercase chars, default = 3 )
    -C #      (min # of uppercase chars, default = 2 )
    -s #      (min # of special chars, default = 1 )
   num        repeat num times

$ mkpasswd
ha3{RNcU

$ mkpasswd -2 -l 10 -s 0
0xntjZpcYq

$ mkpasswd -l 20 20
BiWRjfqbmh}G)D;MCBd4
ZHnwuxltNaPT'uB0&E*Z
JLHxhRgfsk4VlZR,%"gY
CnmkdXostOJfV?U1S,$S
FZaMvtcPnJ9t!-.OMkxB
VQMVHsMpRrRnsdq9<#_p
QzquotAjQaINNKe&4I_!
4QRobVeSXewmipH}X,V<
Z0rqIlhDBgVsAy{o}ZS:
9aBVGsStSBPNokezn<*}
NVVpFatuFMhkw<%+B9In
V1NKcqdcWlnDQt@I#xG:
Dbm7qORQMQVdpuvV{d{^
MVpldADe4sNztLs;.Q%B
WFa9crMuelmRo/C#CXS{
qQnenqQzZ9VsOy"%=RDQ
PDKPoEfhXdjUh.u#sA8-
I7ODEPsgBJwxyvqv:_,G
RHhgYkGycDAedV_0Yd:"
5HLLYdpgjbcPZyi/EB=>


```

## How to build
```
cc -o mkpasswd ./mkpasswd.c
```
