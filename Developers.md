# API

For developers MegaChat has an API.

## Events

The MegaChat API has an event system. You can use this event system in a simple way.

You first have to annotate your methods with **@MegaChatEventHandler** and include a priority much like bukkit event's system.
After annotating you register your listener class to the api.
If no annotated methods are found the plugin will throw a **NoListenersFoundException**.

The events available are:

**PreProcessMessageEvent**
This event is called before MegaChat has processed and sent this message.

**PostProcessMessageEvent**
This event will be called after MegaChat has processed and send this message.
This event is recommended for plugins who want to get the outcome.



### Example

This is the listener class.

    @MegaChatEventHandler(priority = MegaChatEventPriority.MONITOR)
    public void onPostProcessMsgEvent(PostProcessMessageEvent event){
        Bukkit.getLogger().info("A message was processed and sent.");
    }

    @MegaChatEventHandler(priority = MegaChatEventPriority.MONITOR)
    public void onPreProcessMsgEvent(PreProcessMessageEvent event){
        Bukkit.getLogger().info("A message is going to be processed.");
    }

This should be the class where you register your events. This can be your main class or any other class.

    private MegaChatListener ourApiListener = new MegaChatListener();

    public void onEnable(){
        MegaChat.getApi().registerEvents(ourApiListener);
    }

    public void onDisable(){
        MegaChat.getApi().unregisterEvents(ourApiListener);
    }

If you have any issues or just need support then make sure to go to my discord.