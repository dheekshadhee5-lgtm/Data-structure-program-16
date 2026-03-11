# Data-structure-program-16
#include<stdio.h>
#include<ctype.h>
Int stack[20];
Int top=-1;
Void push(int x){
 Stack[++top]=x;
}
Int pop(){
 Return stack[top--];
}
Int main(){
 Char exp[]=”53+2*”;
 Int I,a,b,result;
 For(i=0; exp[i]!=’\0’; i++)
 {
 If(isdigit(exp[i]))
 Push(exp[i]-‘0’);
 Else{
 B=pop();
 A=pop();
 Switch(exp[i])
 {
 Case ‘+’: push(a+b); 
break;
 Case ‘-‘: push(a-b); 
break;
 Case ‘*’: push(a*b); 
break;
 Case ‘/’: push(a/b); 
break;
 }
 }
 }
 Result=pop();
 Printf(“Result = 
%d”,result);
 Return 0;
 OUTPUT
Postfix Expression: 53+2*
Result = 16
