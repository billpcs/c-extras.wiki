#Welcome to the EasyListLibraryForC wiki!


Here you can find some examples of the usage of the functions

For the examples we suppose that the file easylist.c is included using #include "easylist.c"

###Example 1: Creating an empty list.
    int main(void){
        //Create a list named test
	    LIST *test ;
        //Make your list pointing to NULL (optional)
	    newlist(&test) ;
        //Print your list
 	    printlist(test) ; // [ ]
	    return 0;
    }

###Example 2:Initializing your list.
_Because there is not a syntax similar to Python's lst = [ 0 , 0 , 0 ] you can do it in two ways:_
First is to create an empty list and append to it 3 zeros using a **for loop** like so:

    int main(void){          
	    LIST *test ;
	    newlist(&test) ; 
	    int i ;  
 	    for (i= 0 ; i < 3 ; i++) append(0 , &test) ; 
 	    printlist(test) ; // [ 0 0 0 ]
	    return 0;
    }

The second (faster for big numbers way ) is to use the function **filllist** :

    int main(void){
	    LIST *test ;
	    newlist(&test) ; 
 	    filllist(3, &test) ; 
 	    printlist(test) ; // [ 0 0 0 ]
	    return 0;
    }
The **filllist** function initializes the list with the number of zeros you specify as the fist parameter.


###Example 3:Inserting to the list.
The **insert** function inserts to the place specified by the fist parameter , the number specified in the second. Note that **insert** _can not_ insert to the end of a list unless it is empty. You will have to use append to do it. Here is an example:

    int main(void){
	    LIST *test ;
	    newlist(&test) ; 
 	    int i ; 
 	    for (i=0 ; i<5 ; i++){
 		    insert(0 , i , &test) ; 
 		    printlist(test) ; 
 	    } 
	    return 0;
     }

The _OUTPUT_ is:

* [ 0 ] 
* [ 1 0 ] 
* [ 2 1 0 ] 
* [ 3 2 1 0 ] 
* [ 4 3 2 1 0 ] 






    
