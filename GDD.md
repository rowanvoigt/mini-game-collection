### **Intro**

In this prototype, we are testing the fun factor of physics-based co-op puzzles, where each player can only interact with one of two colours of boxes. While this formula has been done before, we want to try adding physics to see if this enhances the experience through an added element of dynamic unpredictability and problem-solving. 
***

### **Technology**

- Game engine: Unity (v2022.3.62f2)

- Coding language: C#

- Assets: Provided by faculty, sourced from [Kenney](https://kenney.nl/)

- Repository host: GitHub
***

### **Objective Statement**

###### **Objective Statement Question**

Using our arcade cabinet game, under MegaSuperAwesome Games, we are attempting to answer the question:

***"Can cooperative puzzle-platforming where each player can only interact with objects of their colour, work in a physics-based scenario?"***

For clarification on our objective... We have taken inspiration from puzzle-platformer games such as *Fireboy and Watergirl*, in which each player is a different coloured character, in touch with different elements. Each player can only interact with objects of their colour/element. We wish to add onto this formula by adding physics-based puzzles into the mix. Take the same concept of only being able to interact with a particular coloured item, but apply physics to it. 

We want to test out whether or not working together in a physics-based environment could be fun, or if it would end up being tedious/frustrating. There is certainly a chance that the sort of "wildcard" physics element could add a bit of unpredictable fun, or some interesting gravity/motion puzzles if the level design allows for it. We hope for the physics to add another layer onto problem-solving, as players will not only need to coordinate in terms of who can interact with what items, but also how to use those items given the unique physics situation. Players will need to think outside the box to use the physics to their advantage, when traditional methods will not cut it.  

###### **Objective Statement Answer**

We believe that, yes, the combination of physics systems with colour-coded co-op puzzle platforming does work well. The physics system lends itself to a fun and unpredictable cycle of trial and error that would otherwise be missing from a game such as this. Physics tend to produce somewhat silly results, which works very well for a co-op game. The physics also have the potential to add another layer of problem solving to puzzles. Players will need to be knowledgeable in regards to how objects behave and what actions they will need to pull off using the game's physics system, in order to achieve the desired outcome. 
***

### **Design Rationale**

If this were to be part of a larger game, our test level would likely be one of many levels that get progressively more difficult as players trek through the larger game. The larger game in question would perhaps be an expanded, fully-fleshed out version of our core concept. 

Every level, there would be a new physics-based challenge that players need to navigate, with less room for error and different physics motions that can be used depending on the situation/item. Players would be required to master the physics and understand how each item behaves differently, as well as how they interact with each other. 

Reaching the more difficult levels, there could be more restrictions and limitations on which players can do what, based on their colour and the item colour. These stricter limitations could lead to more creative thinking about how to use the physics to an advantage, while still needing to keep in mind the restricted player interactions. 
***

### **Mechanic(s)**
The mechanics of our prototype revolve around the physics system, as that is what we are trying to showcase in our experience. The two main mechanics are:

- Pushing boxes of the same colour as the player-character. This is done by simply walking into the box. The player of the opposing colour to the object cannot interact with it, so this must be kept in mind to prevent potential softlocks. The boxes can be used to perform actions such as creating a makeshift bridge or tower, as well as dropping down on something to enable a trigger. 
- Picking up boxes and throwing them. The same colour correspondence rules as the previous mechanic apply to this one as well. Players can pick up a box and throw them to another location. This may come in handy if there is a large gap in the environment and the player needs to throw the object over to a specific spot on the other end of the level. Alternatively, players can experiment with how these boxes interact with each other when they collide- particularly when one is being tossed at another. This could be helpful if, for example, players are unable to reach a box, but they can still influence it through physics if they chuck another box at it. 
***

### **Gameplay Loop**

The general gameplay loop will involve players engaging in a cycle of trial and error. Since this is a physics-based game, there would be plenty of opportunities for players to essentially softlock themselves. This cycle forces them to practice with and learn the physics system. Players might fail the first few attempts at the level because they are not familiar enough with how each object's physics behaves as well as how objects interact with each other based on those physics. 

Our main goal with this gameplay loop is to create an environment where players are encouraged and rewarded for trial and error with the game's physics objects. This would create a large amount of replayability as players attempt to master the physics and learn the level. Players backing themselves into a corner and softlocking themselves is an intended result, as it forces players to look at what they did wrong, restart, and try again until they get it right. They will need to do this again and again until they deduce not only how to navigate the level properly, but more importantly, how to engage with the physics just right to get the desired result (which may require some tricky maneuvering alongside ample knowledge of the in-game physics). 
***

### **Aesthetics**

For the visual style of our prototype, we wish to give off an inviting, playful, and bubbly mood to enhance this wacky physics-driven experience. Since this is a co-op puzzle game, we want the game world to be fun and welcoming, invoking a serene, calming sense in the player. This will hopefully also help to keep players feeling less irritated or frustrated while they attempt to solve each puzzle, as they are surrounded by peaceful, colourful scenes. The vibrant levels will additionally reinforce friendship and working together, as players navigate through a pleasing and charming world. The scenes are lighthearted, which reflects the easy-going nature of solving puzzles together. 
***

### **Level Progression**

The levels in our prototype mainly serve to test the functionality and fun factor of physics within this co-op puzzle platformer formula. Players will need to consider how to stack the boxes on top of each other, and in which order, to progress. 

In the larger picture, these would likely be tutorial levels, showing the player how colours interact with each other, and how the physics behave. While these beginner levels exemplify using stacking and height as a form of playing with physics, later levels would eventually require more complex maneuvers, such are more difficult scenarios to do with height, or new mechanics like throwing. 

These mechanics would likely follow the structure of being introduced in a simple way where players learn the basics, before moving onto more intricate scenarios that require more outlandish solutions. Then, more mechanics would be introduced on their own through the same progression, before multiple mechanics are combined into one puzzle. Puzzles which combine multiple mechanics would be the most difficult, testing players' knowledge on how to use each mechanic individually with the physics system, as well as teaching players how to combine those mechanics using physics.  
***

### **Sources**

###### **Coding Sources**
- Assignment 1 (_Applications of Game Engines_, GAME-10009): 2D Player Controller

###### **Asset Sources**
- [Rolling Ball Assets from Kenney, licensed under Creative Commons CC0](https://kenney.nl/assets/rolling-ball-assets)
- [New Platformer Pack from Kenney, licensed under Creative Commons CC0](https://kenney.nl/assets/new-platformer-pack)
***

### **Code Snippets**

###### **Pickup Zone Code**
```C#
   private void Update()
   {
       if (transform.parent.GetComponent<Team04PlayerController>().direction == "left")
       {
           transform.localPosition -= transform.localPosition;
           transform.localPosition += Vector3.left * 1.3f;
       }
       else if (transform.parent.GetComponent<Team04PlayerController>().direction == "right")
       {
           transform.localPosition -= transform.localPosition;
           transform.localPosition += Vector3.right * 1.3f;
       }


   }

   private void OnTriggerStay2D(Collider2D collision)
   {
       if (collision.gameObject.GetComponent<Team04RedBox>() != null &&
           transform.parent.GetComponent<Team04PlayerController>().PlayerID == Team04PlayerID.Player1 &&
           ArcadeInput.Player1.Action2.Pressed)
       {
           collision.gameObject.transform.parent = gameObject.transform;
       }

       if (collision.gameObject.GetComponent<Team04BlueBox>() != null &&
           transform.parent.GetComponent<Team04PlayerController>().PlayerID == Team04PlayerID.Player2 &&
           ArcadeInput.Player2.Action2.Pressed)
       {
           collision.gameObject.transform.parent = gameObject.transform;
       }
   }
```

###### **Example of Box Code**
```C#
private void Update()
{
    if (transform.parent != null)
    {
        transform.localPosition = transform.parent.localPosition - transform.parent.localPosition;
    }
}

public void ThrowBox()
{
    if (GetComponentInChildren<Team04BlueBox>() != null && ArcadeInput.Player2.Action2.Pressed)
    {
        transform.parent = null;
        rb2d.velocity += Vector2.one;
    }
}
```

###### **Player Controller Code**
```C#
   void Update()
   {
       float axisX = ArcadeInput.Players[(int)PlayerID].AxisX;

       if (axisX < 0)
       {
           direction = "left";
       }
       else if (axisX > 0)
       {
           direction = "right";
       }

       rb.velocity = new Vector2(axisX * playerSpeed, rb.velocity.y);

       if (ArcadeInput.Players[(int)PlayerID].Action1.Pressed && GroundCheck())
       {
           rb.velocity = new Vector2(rb.velocity.x, jumpSpeed);
       }

       if(ArcadeInput.Player1.Action2.Pressed == true && GetComponentInChildren<Team04RedBox>() != null) 
       {
           GetComponentInChildren<Team04RedBox>().ThrowBox();
       }

       if (ArcadeInput.Player2.Action2.Pressed == true && GetComponentInChildren<Team04BlueBox>() != null)
       {
           GetComponentInChildren<Team04BlueBox>().ThrowBox();
       }
   }

   private void OnValidate()
   {
       rb = GetComponent<Rigidbody2D>();
   }

   bool GroundCheck()
   {
       bool check = Physics2D.Raycast(transform.position, Vector2.down,
           groundCheckLength, groundLayer);

       return check;
   }

   private void OnDrawGizmosSelected()
   {
       Gizmos.color = Color.green;
       Gizmos.DrawLine(transform.position, transform.position + Vector3.down * groundCheckLength);
   }
```
***

### **Prototype Progression**

###### **Scrapped Ideas**
- During the conceptualization of our prototype, one idea we had was a timing-based series of challenges, similar to the minigame _Megaton Punch_ from _Kirby Superstar_ (1996). This would see players competing against each other to time various quick-time events as accurately as possible. We ultimately went forward with a cooperative experience, as we figured that could make our prototype stand out more, as opposed to a competitive game.
- We had originally planned to incorporate a level reset button, to make replayability much easier, however we deemed this to be a relatively unimportant feature compared to the other work we needed to do.

###### **Changed Ideas**
- Earlier on in development, we had intended for the prototype to take place throughout one larger level. However, we made the decision to switch to two smaller levels, as this was easier to develop, and the bite-sized nature of the levels lends itself more to a short, arcade-like experience with speedy gameplay and easy replayability.

***

### **Documentation Photos**

###### **Level Concept Art 1**
![LevelConcept1](DocumentationPhotosUpdated/LevelConcept1.png)

###### **Level Concept Art 2**
![LevelConcept2](DocumentationPhotosUpdated/LevelConcept2.png)

###### **Level Development Screenshot 1**
![LevelDev1](DocumentationPhotosUpdated/LevelDev1.png)

###### **Level Development Screenshot 2**
![LevelDev2](DocumentationPhotosUpdated/LevelDev2.png)

###### **Level Development Screenshot 3**
![LevelDev3](DocumentationPhotosUpdated/LevelDev3.png)


