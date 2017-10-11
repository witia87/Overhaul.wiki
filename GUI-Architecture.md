This chapter contains information detailing the architecture of the GUI. Graphic Users Interface is defined in contrast to the physics model in which all action takes place, and to the logic model which controls the flow of the narrative and all the prg/board game aspects are performed. GUI does not affect the game in any way other then presenting the world and logic aspects to the user, and informing world and logic models about user intentions.

**Vector spaces**  
### World Space  
Vector space where all physics (model) calculations are performed.

**Camera Space**  
A 2-dimentional vector space (World Space is 3D) in which the camera moves over the real World Space. Transformation from World Space to Camera Space is defined as an ortogonal projection do the plane (45deg around y axis, 30deg around x axis), then rescaled by the Rescale parameter.

**Gui Space**  
