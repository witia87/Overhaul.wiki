### Usage of the Event Functions in this project:  
1. **Awake** - components use this function to initialize themselves. Components cannot assume that other Components are already initialized, so no references can be injected/used. They already exist however, so Components should use this function to perform injections of the other MonoBehaviours.
`protected virtual void Awake()
        {
            _cameraStore = GetComponent<ICameraStore>();
        }`

2. **Start** - All Components are already initialized at this point. Setting up the initial states, that require referencing to stores should be performed here.
3. **Update** - Should be used for presentation purpose. Also logic operations that does not affect Unity physics should be performed here.
4. **Fixed Update** - this is the only function that can perform operations that directly interfere with Unity's physics engine: adding Forces, Torques for non-kinematic Rigidbodies, modifying positions of kinematic Rigidbodies. Presentation GameObject can not be modified within FixedUpdate methods.

More information about the Unity's execution order: https://docs.unity3d.com/Manual/ExecutionOrder.html