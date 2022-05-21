## The Ports
The ports are how we communicate to everything. They are the blood through which the coordinator heart pumps. To give a short explanation, there are total of 20 ports in the game that act as a stacked queue (first in, first out) of strings. By default there can be 50 string messages in each port, but this can and MUST be maxed to 100 in the options menu. Since each port can only handle strings, we can use JSONs to populate each port with way more data than you'd normally would. Additionally, we make full use of both peek (which only reads the top of the stack) and read (which does what peek does but removes that entry) to keep things simple.

Below is every port we use and what they are used for. I also have this documented in the coordinator.

### **Port 1** : GLOBAL : JSON array
This is a JSON list of all hacking targets issued by the coordinator. It contains all the static information that other servers could use for their needs. Generally the hack-daemon only really cares about the target's name. Rest is obtained on the fly using their relative commands (TODO: could be improved for efficient memory!)
> Target Info	[{Target, Money Threshold, Max Money, Min Security}]

	 
### **Port 2** : GLOBAL : JSON array
This is a JSON list of all servers running our hack-daemon or easy-hack scripts and their RAM information. Generally only used by the check-status script.
> Host Info	[{Host, RAM}]

### **Port 3** : GLOBAL : JSON array 	
This is a JSON list of all our targets' current status. Used heavily by hack-daemons who want to work out how many threads are working on any particular task. With this information we can accurately calculate how many threads are remaining to reach any specific goal. (Hacking: to hack as long as we are above 75% max money. Weaken: to do so generally when the security + security risk is over the threshold. Grow: when target is not at 100% max money)
> Target Status [{Target, Security Risk, Hack Threads, Hack RAM Used, Weaken Threads, Weaken RAM Used, Weaken Grow Threads, Grow RAM Used}]

### **Port 4** : GLOBAL : JSON
A simple JSON object that only contains the RAM usage and totals of all servers in the botnet. Do know that this information is usually slow/out of sync due to the multi-threaded nature of each script. Mainly used by check-status.
> RAM Info  {Total RAM Available, Total RAM Used}

### **Port 5** : GLOBAL : JSON array
This is a JSON list of all the servers not suitable as hacking targets. So long as they have money, we can use them to increase the player's hacking skill. No checks are needed for these servers. Whatever a hack-daemon has left is used on a random target in this list.
> EXP Status	[{Target, Hack Threads, Hack RAM Used, Weaken Threads, Weaken RAM Used, Weaken Grow Threads, Grow RAM Used}]

### **Port 6** : GLOBAL : JSON array
This is a JSON list of each target's lock status. Race conditions is always a problem in multi-threaded environments and this is to deal with this. A hack-daemon cannot decide to hack, grow, or weaken until it confirms that it has that task locked by the coordinator. Once it does, it will run it's task and report back to the coordinator that it is done with its lock. If the coordinator does not hear back within 10 seconds, it will clear it regardless (this should only happen if the hack-daemon broke or server deleted).
> Lock Info 	[{Target, Hack Lock, H Lock Time, Weaken Lock, W Lock Time, Grow Lock, G Lock Time}] 	
  
### **Port 11** : HOME : RAW string stack
This is a raw stack of server names that are running a hack-daemon. The coordinator will populate Port 2 with this information.
> (Host added to botnet)

### **Port 12** : HOME : RAW string stack
This is a raw stack of server names that have been removed from the botnet. Only ever used by the buy-server script when it deletes an obsolete server.
> (Host deleted from botnet)

### **Port 13** : HOME : RAW JSON stack 
This is a raw stack of JSONs that hack, grow, and weaken scripts push their information to. The coordinator uses this to populate Port 3's information.
>  Incoming Task Info {Target being worked on, Task, Done?, Threads, RAM, Security Risk}

### **Port 14** : HOME : RAW JSON stack
Same as above but for EXP tasks. The coordinator uses this to populate Port 5's information.
> Incoming EXP Task Info {EXP being worked on, Task, Done?, Threads, RAM}

### **Port 15** : HOME : RAW JSON stack
A raw stack of JSONs that come from the hack-daemons in the botnet. These are typically given the first come, first serve treatment. If a lock is available, whoever gets it first will receive the lock while the rest are tossed out. Sleep timers on the hack-daemon prevent them from requesting locks repeatedly.
> Incoming Lock Info {Target for lock, Host, Task, Done?} 

### **Port 19** : FLAG : RAW String 
A global flag meant only for the running stock-bot. The command (which can be sent by running liquidate.js) will force the stock-bot to sell all stocks before killing themselves. Use this when you are about to jump from one run to the next!
> Someone sent a sell all stocks command (Sell all command [anytext])

### **Port 20** : FLAG : RAW String 
A global flag used by most on going scripts. Once this command is sent (by running send-kill.js), hack-daemons, easy-hacks, and the buy-server script will cease, leaving behind any grow, weaken, or hack scripts to continue running until their task is done. The coordinator, check-status, stock-bot, and hacknet-mgr will continue running, however.
> Someone sent a kill all command (Kill all command [anytext])