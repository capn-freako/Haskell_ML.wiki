To get up and running with *Haskell_ML* right now, follow these steps in order:

1. Only if you haven't already, [install Stack](https://www.stackage.org) on your machine.

1. Clone this repository to your machine, by:

    1. Right-clicking on the `<> Code` link, above left, and selecting *Open in new tab*.

    1. In that new tab, clicking on the `Clone or download` button, then on the *copy link* button:

        ![Cloning screen shot](img/cloning.png)

    1. From a command prompt within the parent directory for this project, type the following:

        - `git clone ` (Leave a space after "clone".)
        - <your particular key combo for "Paste."> (Mac: \<CMD-V\>, Windows: \<CTRL-V\>)
        - \<RETURN\>

        You should see something like this:

        ```
        Davids-Air-2:tmp dbanas$ git clone git@github.com:capn-freako/Haskell_ML.git
        Cloning into 'Haskell_ML'...
        remote: Counting objects: 287, done.
        remote: Compressing objects: 100% (85/85), done.
        remote: Total 287 (delta 72), reused 141 (delta 48), pack-reused 121
        Receiving objects: 100% (287/287), 68.68 KiB | 89.00 KiB/s, done.
        Resolving deltas: 100% (121/121), done.
        ```

1. From your command prompt, test your new installation of *Haskell_ML*, by executing the following commands in order:

    1. `pushd Haskell_ML/`
    
    1. `stack setup`
    
    1. `stack test`

    You should see a lot of downloading, building, registering, etc.
    The final output you should see, before getting your command prompt back, should look like this:

    ```
    Progress: 6/7Training network...
                                                   
                                                   
                                                   
                                                   
            -#######=.                             
          -#############-                          
         -###############=                         
         =################.                        
         -###############-                         
          .=###########=.                          
              .--==--.                             
                            -#########=            
                          -##############          
                          ################         
                          =###############.        
                           #############=          
                             =########-            
                                                   
                                                   
                                                   
                                                   

             
    haskell-ml-0.4.2: Test suite fcnTest1 passed
    Completed 7 action(s).
    ```

    If you see something similar to the above, congratulations!
    You have successfully installed the *Haskell_ML* package. :)

1. Try running the *iris* example, by executing the following command from the same command prompt:

    `stack exec iris`

    Use the example terminal session, below, to guide you in responding to the prompts and verifying the correctness of your output.

    **Note:** Your output doesn't need to match that, below, exactly, in order to be correct, but it should be similar.

    ```
    Davids-Air-2:Haskell_ML dbanas$ stack exec iris
    Reading in data...
    Done.
    Please, enter a list of integers specifying the width
    of each hidden layer you want in your network.
    For instance, entering '[2, 4]' will give you a network
    with 2 hidden layers:
     - one (closest to the input layer) with 2 output nodes, and
     - one with 4 output nodes.
    [10,5]
    Great! Now, enter your desired learning rate.
    (Should be a decimal floating point value in (0,1).
    0.05
    And, finally, the number of epochs you'd like to run.
    (Should be an integer between 120 and 10,000.)
    120
    Test accuracy: 1.0
    Training accuracy:
            ^
     9.4e-1 |                                                     *******
            |                                           **********       
            |                                 **********                 
            |                            *****                           
            |                     *******                                
            |   ******************                                       
            |  *                                                         
            |                                                            
            | *                                                          
            |                                                            
     3.3e-1 |*                                                           
            |0________________  40________________  80________________ 120>

    Average variance in layer 1 weights:
            ^
     2.6e-4 |              ***                                           
            |             *   *                                          
            |            *     *                                         
            |           *                                                
            |          *        *                                        
            |        **          *                                       
            |*    ***             *                                      
            | ****                 *                                     
            |                       **                                   
            |                         ****                               
     9.3e-6 |                             *******************************
            |0________________  40________________  80________________ 120>

    Average variance in layer 2 weights:
            ^
     1.8e-4 |               ***                                          
            |              *                                             
            |             *    *                                         
            |                   *                                        
            |            *       *                                       
            |           *         *                                      
            |          *           *                                     
            |         *             *                                    
            |*     ***               **                                  
            | *****                    ****                              
     1.2e-5 |                              ******************************
            |0________________  40________________  80________________ 120>

    Average variance in layer 3 weights:
            ^
     1.5e-3 |*                                                           
            |                                                            
            |                                                            
            |                *                                           
            |              ** **                                         
            |             *     **                                       
            |            *        *                                      
            |           *          **                                    
            |         **             ****                                
            |      ***                   ********************************
     3.3e-5 | *****                                                      
            |0________________  40________________  80________________ 120>

    Average variance in layer 1 biases:
            ^
     2.6e-4 |               **                                           
            |              *  *                                          
            |                  *                                         
            |             *     *                                        
            |            *       *                                       
            |                                                            
            |           *         **                                     
            |          *            *                                    
            |         *              ***                                 
            |       **                  *********                        
     5.7e-6 |*******                             ************************
            |0________________  40________________  80________________ 120>

    Average variance in layer 2 biases:
            ^
     8.0e-5 |              **                                            
            |*            *  *                                           
            |            *    *                                          
            |                  *                                         
            |           *       *                                        
            |                    *                                       
            |          *          *                                      
            |         *            *                                     
            |                       **                                   
            |       **                *********                          
     3.5e-6 | ******                           **************************
            |0________________  40________________  80________________ 120>

    Average variance in layer 3 biases:
            ^
     3.7e-3 |*                                                           
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
     1.4e-6 | ***********************************************************
            |0________________  40________________  80________________ 120>

    ```

1. If that worked, try running the *ConCat* version:

    `stack exec iris-concat`

    This will test your successful downloading, building, and linkage to [Conal's *ConCat* library](https://github.com/conal/concat), which provides an exciting new approach to doing automatic differentiation, as well as many other things.

    Use the example terminal session, below, to assist you in responding to prompts and verifying correct behavior.

    ```
    Davids-Air-2:Haskell_ML dbanas$ stack exec iris-concat
    Learning rate?
    0.05
    Number of epochs?
    120
    Reading in data...
    Done.
    Test accuracy: 0.9666666666666667
    Training accuracy:
            ^
     9.8e-1 |                          *********** **********************
            |                 *********           *                      
            |             ****                                           
            |           **                                               
            |          *                                                 
            | *********                                                  
            |                                                            
            |                                                            
            |                                                            
            |                                                            
     3.3e-1 |*                                                           
            |0________________  40________________  80________________ 121>

    Average variance in layer 1 weights:
            ^
     8.3e-4 |     *                                                      
            |      *                                                     
            |    *                                                       
            |                                                            
            |       *                                                    
            |   *                                                        
            |        *                                                   
            |  *                                                         
            |**       *                                                  
            |          **             **********************             
     2.7e-5 |            *************                      *************
            |0________________  40________________  80________________ 120>

    Average variance in layer 2 weights:
            ^
     1.3e-3 |     *                                                      
            |    * *                                                     
            |                                                            
            |                                                            
            |   *   *                                                    
            |                                                            
            |* *     *                                                   
            | *                                                          
            |         *                                                  
            |          ****        **********************                
     2.2e-5 |              ********                      ****************
            |0________________  40________________  80________________ 120>

    Average variance in layer 3 weights:
            ^
     5.7e-3 |*                                                           
            |                                                            
            |                                                            
            |     **                                                     
            |                                                            
            |    *  *                                                    
            |        *                                                   
            |   *                                                        
            |  *      **                 *********                       
            | *         *****************         *********              
     1.2e-4 |                                              **************
            |0________________  40________________  80________________ 120>


    Average variance in layer 1 biases:
            ^
     3.3e-4 |     *                                                      
            |    *                                                       
            |      *                                                     
            |                                                            
            |   *                                                        
            |       *                        ***                         
            |  *                         ****   ****                     
            |        *                ***           ***                  
            | *       *        *******                 ***               
            |*         ********                           *******        
     3.4e-5 |                                                    ********
            |0________________  40________________  80________________ 120>

    Average variance in layer 2 biases:
            ^
     1.2e-3 |*                                                           
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |   **                                                       
            |  *  *                                                      
            | *    *                                                     
            |                                                            
            |       **         ***************                           
     3.1e-6 |         *********               ***************************
            |0________________  40________________  80________________ 120>

    Average variance in layer 3 biases:
            ^
     2.2e-2 |*                                                           
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
            |                                                            
     2.4e-5 | ***********************************************************
            |0________________  40________________  80________________ 120>
    ```

That's it! If you've made it this far, you're right on track and ready to start experimenting on your own. :)

Suggestions for further exploration:

- Explore [the code](https://github.com/capn-freako/Haskell_ML).

- Check [the FAQ](faq).

- Explore [Conal's _ConCat_ repository](https://github.com/conal/concat).
