# Welcome to the GameOfLife wiki!

### By Keiron Jerome, William Chiu, James Rohan Gangavarapu


### Made Conway's Game of Life. 

### Used O(n^2) search algorithm. 






foreach (Row){

   foreach (Column){

       NumNeighbors = getNumNeighbors(Row,Column);  
       
       if(CurrentState_Arr[Row][Column]==1){ //Alive
          ...ApplyRules...
          ...ChangeTableColors...
       }else if(CurrentState_Arr[Row][Column]==0){ //Dead
          ...ApplyRules...
          ...ChangeTableColors...
       }

   }//End for Row
}// End for Column



Developed Using HTML, CSS, JQuery and JavaScript 