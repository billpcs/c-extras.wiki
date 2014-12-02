###Example 1: Creating an empty list.
    int main(void){
        //Create a list named test
	    NODE *test ;
        //Make your list pointing to NULL (optional)
	    newlist(&test) ;
        //Print your list
 	    printlist(test) ; // [ ]
	    return 0;
    }

###Example 2:Initializing your list.
There are many ways to do it: Fist it's the standard way
Create an empty list and append to it 3 zeros using a **for loop** like so:

    int main(void){          
	    NODE *test ;
	    newlist(&test) ; 
	    int i ;  
 	    for (i= 0 ; i < 3 ; i++) append(0 , &test) ; 
 	    printlist(test) ; // [ 0 0 0 ]
	    return 0;
    }

The second (faster for big numbers way ) is to use the function **filllist** :

    int main(void){
	    NODE *test ;
	    newlist(&test) ; 
 	    filllist(0, 3 , &test) ; 
 	    printlist(test) ; // [ 0 0 0 ]
	    return 0;
    }
The **filllist** function creates a list with the number you specify as the first parameter, with length that you specify as the second parameter. If you call filllist on a non-empty list it will erase it and create a new one. 

Finally if you want to give certain values to your list you can use **setlist** function.

     int main(void){
	    // Create the list
	    NODE *lst ;
	    // Make it point to NULL (optional)
	    newlist(&lst) ; 
	    // Create an int array to transform into a list
 	    int arr[] = { 1, 2, 3, 4 , '\0'} ; 
 	    // Takes the array and makes it into a list
 	    setlist(arr , &lst) ;
         // Print out the list in a nice format.
 	    printlist(lst) ; // [ 1 2 3 4 ]  
	    return 0;
     }

**CAREFULL** You must always initialize the array so that its last value is '\0' character in order for the function to work correctly.



###Example 3:Inserting to the list.
The **insert** function inserts to the place specified by the fist parameter , the number specified in the second. Note that **insert** _can not_ insert to the end of a list unless it is empty. You will have to use append to do it. Here is an example:

    int main(void){
	    NODE *test ;
	    newlist(&test) ; 
 	    int i ; 
 	    for (i=0 ; i<5 ; i++){
 		    insert(i , 0 , &test) ; 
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

###Example 4 : Getting the length.
    int main(void){
	    NODE *lst ; newlist(&lst) ;
	    int  i  ; 
	    for (i = 0 ; i < 5 ; i++){
		    append(i , &lst) ; 
	    }
	    printlist(lst) ; // [ 0 1 2 3 4 ]
	    printf("> Length: %d\n", length(lst) ); // > Length: 5
	    return 0;
    }


###Example 5: Getting items.

     int main(void){
	    NODE *lst ; newlist(&lst) ;
	    int  i  ; 
	    for (i = 0 ; i < 10 ; i++){
		    append(i , &lst) ; 
	    }
            for (i = 0 ; i < length(lst) ; i++){
		    printf("%d ", getitem(i , lst) );
	    }
	    return 0;
     }

OUT: 0 1 2 3 4 5 6 7 8 9

###Example 6: Summing your list.

    int main(void){
	    NODE *lst ; newlist(&lst) ;
	    int  i  ; 
	    for (i = 0 ; i < 100000 ; i++){
		    append(i , &lst) ; 
	    }
            printf("> %lld\n", sum(lst) ); //> 4999950000
    }

To demonstrate the speed of sum() function against the classic iteration way:

    int main(void){
	    NODE *lst ; newlist(&lst) ;
	    int  i  ;
	    long long sumoflist = 0 ; 
	    for (i = 0 ; i < 100000 ; i++){
		    append(i , &lst) ; 
	    }
            for (i = 0 ; i < length(lst) ; i++){
        	    sumoflist += getitem(i , lst) ; 
            }
            printf("> %lld\n", sumoflist ); //> 4999950000 
    }

The times using **time** command:

1) **sum() function** : 

                        real	0m0.008s
                        user	0m0.000s
                       


2) **Classic iteration** : 

                          real	0m16.438s
                          user	0m16.443s
                          




###Example 7: Removing items from your list.

      int main(int argc, char const *argv[])
      {
	     NODE *lst ; newlist(&lst) ;
	     int i  ; 
	     for ( i = 0 ; i < 10 ; i++){
		    append(i , &lst) ;
	     }
	     printlist(lst) ; // ( 0 1 2 3 4 5 6 7 8 9 )
	     removeitem(7 , &lst) ; 
	     printlist(lst) ; // ( 0 1 2 3 4 5 6 8 9 )
	     dellist(&lst) ;  
	     return 0;
       }   