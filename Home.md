public void faceNorth ( ) 
{
   while (!facingNorth ( ) )
   {
	turnLeft ( ) ;
   }
}



public void faceEast ( )
{
    While (!facingEast ( ) )
    {
     	turnLeft ( ) ;
    }
}



public void faceWest ( )
{
    While (!facingWest ( ) )
    {
     	turnLeft ( ) ;
    }
}



public void faceSouth ( )
{
    While (!facingSouth ( ) )
    {
     	turnLeft ( ) ;
    }
}



public void turnRight()

    {
        turnLeft();
        turnLeft();
        turnLeft();
    }

 

public void turnAround()

    {
        turnLeft();
        turnLeft();
    }



public void findBeeperAtAdjacentCorner ( ) 
    {
        if (!nextToABeeper ( ) ) 
        {
            turnAround ( ) ;
            move ( ) ;
            turnLeft ( ) ;
            move ( ) ;
        }
    }



public void findNextBeeper()
{
  move();
        while (!nextToABeeper ( ) )
         {
               findBeeperAtAdjacentCorner ( ) ;
         }
        while (nextToABeeper ( ) ) 
        {
 pickBeeper ( ) ; 
        }
}


public void goToWall()
{
	If (frontIsClear())
	{
move();
}
}

/**
     * finds the direction to go
     * @precondition on a corner with one or more beepers
     * @postcondition facing the next direction 
     */
    public void findDirection ( ) 
    {
        if(nextToABeeper ( ) )
        {
            pickBeeper ( ) ;
            if(nextToABeeper ( ) )
            {
                pickBeeper ( ) ;
                if(nextToABeeper ( ) )
                {
                    pickBeeper ( );
                    if(nextToABeeper ( ) )
                    {
                        pickBeeper ( ) ;
                        faceSouth ( ) ;
                        turnLeft ( ) ;
                    }
                    else
                    {
                        faceSouth ( ) ;
                    }
                }
                else 
                {
                    faceWest ( ) ;
                }
            }
            else
            {
                faceNorth ( ) ;
            }
        }
    }

    /**
     * looks for next clue
     * @precondition begins on corner that had beepers
     * @postcondition ends on corner that had beepers that robot just picked up
     */
    public void findNextClue ( ) 
    {
        reachBeeper ( ) ;
        findDirection ( ) ;
    }

    /**
     * finds the treasure
     * @precondition starts at the start of treasure hunt
     * @postcondition ends where the treasure is
     */
    public void findTreasure ( ) 
    {
        while (!nextToABeeper ( ) )
        {
            findNextClue ( ) ;
        }
    }

