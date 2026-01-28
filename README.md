//? Arithmatic Operators
console.log("hello"+"hi");
console.log("hello"+10);
console.log("10" + "10");
console.log(10+20+10+10);
console.log("10",10+10);

//++ (a++)
let a=1;
console.log(a++);
//(++a)
// let b=1
console.log(++a);
 
console.log(a++ + a++ + ++a);

//-- (a--)
let b=1;
console.log(b--);
console.log(--b);
let age =20;

// age=age+2;
age+=2;
console.log(age);
 
 
console.log(age);

// //? Comparison Operators
console.log(20=="20");
console.log(20!="15");
console.log(20==="20");
console.log(20!=="20");
console.log(20>15);
console.log(20<15);
console.log(20>=15);
console.log(20<=15);
console.log(20=="20");
console.log(20==="20");

document.write("hello world");
document.writeln("hello world");
document.writeln("welcome to js");

console.log(10!=20);

//!==
console.log(10!=="10");
console.log("10"!==20);
console.log("10"!==10);

//logical and operator
console.log(10<20&&20>15);
console.log(10>20&&20>15);

//logical or operator
console.log(10<20||20>15);
console.log(10>20||20>15);
//logical not operator
console.log(!true);
console.log(!false);
console.log(!"");
console.log(!0);
console.log(!null);
console.log(!undefined);

//ternary operator(?;)
// condition ? statement1 : statement2;
let num=6;
console.log(num%2==0 ? "even number" : "odd number");
let age1=18;
console.log(age1>=18 ? "eligible for vote" : "not eligible for vote");
let marks=75;
console.log(marks>=60 ? "first division" : marks>=50 ? "second division" : marks>=40 ? "third division" : "fail");
let mk = 90 ;
console.log(mk>100 ? "enter valid marks" : mk>90 ? "A" : mk>80 ? "B" : mk > 30 ? " pass" : "fail");
//?if statement
 let age2=20;
 if(age>=18){
    console.log("eligible for vote");  
 }
 //?if else statement
 
 let num1=12;
 if(num1%2==0){
    console.log(num1 + " is even number");
   
 }
 else{
    console.log(num + " is odd number");
   
 }

 //?else if ladder
 
 let marks1= 96;
 if(marks1 > 90){
    console.log("A");
   
 }
 else if(marks1>80){
    console.log("B");
   
 }
 else if(marks1>70){
    console.log("C");
   
 }
 else{
    console.log("D");
   
 }
 
 let age3=10;
 let hasid=true;
 if(age3>=18){
    if(hasid===true){
        console.log("he can vote");
       
    }
    else{
        console.log("he has no voterid");
       
    }
 }
 else{
    console.log("he is not eligibe");
   
 }
