Swapping of two numbers
#include<stdio.h>
int main ()
{
    //swapping of two numbers using scanf or using user data 
   int a,b, temp;
    printf("a: ");
    scanf("%d", &a);
    
    printf("b ");
    scanf("%d", &b);
    //Swapping actually hoti kaise h
    temp = a;
    a = b;
    b = temp;

    printf("After Swapping:\n");
    printf("a = %d\n", a);
    printf("b = %d", b);
    
    return 0;
 }
