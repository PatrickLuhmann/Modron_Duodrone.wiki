Modron_Duodrone is a hierarchy of classes representing objects that will be drawn on screen.

PLObject

The base class is PLObject.

What things do all objects have?

* Location - every object is somewhere, otherwise there would be no reason for it to exist. If there is a need to keep objects that are not "somewhere", they can be kept in a "do not render" container, or a flag could be added to the class.
* Size - every object has a size. There is probably enough need to allow a size of 0 for special cases to just put it in from the beginning. Such an object could still impact its environment. It seems reasonable that such an object would not be drawn on the screen, regardless of any other attributes (such as having a bitmap or shape assigned).
  * How is size defined? What is the relationship to Location? Not everything is a rectangle with the origin at the upper-left corner (although most things are or can be). Does shape need to be an additional attribute, or is it used instead of size, or is it best to create a subclass for an object with a strange shape?
* Velocity - it is common for graphical objects to be animated, which means they have a velocity. It is easy enough to set the velocity to 0 for stationary objects.
  * A stationary object might still be animated. For example, it could change its appearance. Would velocity be used for this, or something else? Is there a way to make such animation generic, or would each such object need to be its own subclass so its animation can be represented in code? What about registering a callback function?
* Appearance - There are many different ways an object can be rendered. Using a bitmap is common; note that the size of the bitmap is not tied to the size of the object, so scaling needs to be taken into account. An object could be a pre-defined shape, such as a circle or rectangle, but what about a custom shape? Like animation, could there be a callback function to draw an object line-by-line or even pixel-by-pixel? Text is another special case. Android provides methods for drawing text using fonts, sizes, effects, etc. so there is no reason to reinvent this. One odd thing is that the location of the text is given by specifying the lower-left corner, not the upper-left corner, so this difference needs to be taken into account.

What things do all objects do, or have done to them?

* draw() - the whole point is to render the objects to the screen, so they all must be able to be drawn.
* updatePosition() - many objects will be moving, so their position will need to be updated every frame. Given the amount of time that has passed since the last frame, the new position is determined based on the object's velocity.
* updateVelocity() - where there is velocity there is often acceleration. There needs to be a way to apply acceleration caused by other objects. A velocity change could also be due to specific events.
  * Should the object calculate delta-V itself, or is that the responsibility of the caller? I think it tends to be best to keep the object simple. The caller knows much more about the environment than the object so that is where the complexity should be.
  * How many different ways can velocity be changed? Adding is obvious. What about multiplying/scaling?
* modify size, shape, etc. - There are many different aspects to this; update later. Again there are linear changes and scaling changes. Anything else?
* which attributes, if any, should <b>not</b> have a "get" method?
* contains / collision / intersects () - it is common for animated games to implement collision detection. How should this be done? Is this something that should be a non-class helper function? Simple shapes are straight-forward. What about unusual shapes?
* selection - I had originally considered the concept of objects knowing when they had been "selected" so that they could modify their appearance. However, I am no longer sure this makes sense. In many cases the concept will simply not apply. In others, it may be more complicated. What about an object that changes its appearance each time it is touched? Should the object itself know how to handle this? Or does this kind of thing need to be handled by the app, which would use the PLObject primitives to make whatever changes were necessary?

# Examples Of Objects

## A Playing Card

A playing card has two main aspects: the meaning of the card and its visual presentation to the player. The meaning will be represented directly in the PlayingCard class, while the visual part will be represented by a PLObject inside the PlayingCard class. 

During game play, an individual card will be in several different states. At the beginning, it will likely be in a deck, which means that it will not be displayed. It could then move to a player's hand, where it might be displayed at all times, or maybe there is a separate screen for displaying the cards in the hand. Next, the card could be put into play on the game board. Again, the card could be displayed on the screen, or it could be hidden on a separate screen. Eventually it might wind up on a discard pile, which is like a deck but often with the top card face up, which means it might be displayed to the player. If so, it would eventually be covered by the next card added to the discard pile. It might eventually be shuffled back into the original deck, and the whole cycle starts over again.

From this description, we can see that an individual card will only be displayed on the screen in certain circumstances, and probably for only a limited part of its existence. When the card is not being displayed, it doesn't have a location, let alone a velocity or anything else. At this point it is the responsibility of the app to manage its context; the PLObject portion does not have any concept of decks or hands or piles. The size of the card could be different depending on the context; it could be "large" in a hand display but "small" (or even replaced with an icon) when the game board is displayed.

