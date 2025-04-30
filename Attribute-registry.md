Many things can be registered with attributes. The AttributeUtilities class caches every class with an attribute extending the ClassAttribute class. A tuple array of every class can be retrieved with the AttributeUtilities helper method.

# Built in attributes
Block, Item, BlockEntity, Entity, EntityBehavior attributes are built in and will automatically register those with the classes name, if the class is one.

Effect can be used on classes extending Effect to register it, which will enable the effect behavior on entities.

# Game systems
GameSystem can be used on GameSystems to automatically register them like ModSystems. A NetworkedGameSystem exists with a network implementation already.