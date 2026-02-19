# first-project
#include <stdio.h>

void umutLocal( void );
void umutStaticLocal( void );
void umutGlobal( void );

int x = 1;

int main( void )
{
    int x = 5;

    printf("local x in outer scope of main is %d\n", x );

    { 
        int x = 7; 

        printf( "local x in inner scope of main is %d\n", x );
    } 

    printf( "local x in outer scope of main is %d\n", x );

   umutLocal(); 
    umutStaticLocal(); 
    umutGlobal(); 
    umutLocal(); 
    umutStaticLocal(); 
    umutGlobal(); 

    printf( "\nlocal x in main is %d\n", x );
    return 0; 
} 

void umutLocal( void )
{
    int x = 25; 

    printf( "\nlocal x in umutLocal is %d after entering umutLocal\n", x );
    x++;
    printf( "local x in umutLocal is %d before exiting umutLocal\n", x );
} 

void umutStaticLocal( void )
{
    static int x = 50;

    printf( "\nlocal static x is %d on entering umutStaticLocal\n", x );
    x++;
    printf( "local static x is %d on exiting umutStaticLocal\n", x );
} 

void umutGlobal( void )
{
    printf( "\nglobal x is %d on entering umutGlobal\n", x );
    x *= 10;
    printf( "global x is %d on exiting umutGlobal\n", x );
}
