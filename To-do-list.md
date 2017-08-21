## View:  
1. Extend gun animator to 16 directions.
2. Extend legs animator to make steps from left leg to right leg properly.
3. Add Crouching animations to Legs and Torso animators.
3. Prototype animator for Unit falling down and loosing its balance.
4. Add recognizing the balance (left leg/right leg) of the Unit's model. (requires model to provide information about current balance) (??)
5. Regulate Physics materials and modules parameters so the Units movements are attractive to steer.
6. Create example 3D scenery that would look good with the Pixelation framework. (best would be without the use of textures so that the  Fracturing and Destruction can be used properly.

## Model:  
1. Add crouching functionality
2. Add BulletsPresenter (the are fully interpolated atm.) and generalize it to a Module3DPresenter which will make rotations discreet (to 8, or 16 directions?)
3. Remove Slots, and simplify mounting logic.
4. Extend Unit's movement mechanics so it changes balance from left foot, to the right. (??)
5. Add universal Object pooling and use it to improve performance of bullets shooting.
6. Optimize AI performance: add pathfinding co-routines and limitations.
7. Test and analyze applicability of Fracturing and Destruction lib (https://www.assetstore.unity3d.com/en/#!/content/9411) (requires view to  