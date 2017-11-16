MULT

R2=R1*R0

R2=0
while (R1>0){
      R2=R2+R0
      R1=R1-1
}

FILL             P=SCREEN
          (LooP) if(P>=24576)gotoEnd
                 m[p]=-1
                 P=P+1 goto Loop
           (END) 
getkey()
D=key

@24576 /KBD
D=M

@SCREEN    P=SCREEN
while P<24576{
m[P]=-1
P=P+1
}

@SCREEN
D=A
@P
M=D

@P
D=A
@24576
D=D-A
@End
0:JMP



