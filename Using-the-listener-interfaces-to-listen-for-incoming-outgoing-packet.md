You can implement the interfaces `de.teleportaura.simplepackets.api.event.InboundPacketlistener` and 'de.teleportaura.simplepackets.api.event.InboundPacketlistener' to create a new listener that listens either for incoming
or outgoing packets. Note that both interfaces are generic, meaning that you have to specify which type of packet you want to listen to.
For a list of existing packets, see [wiki.vg](https://wiki.vg/). Please note however, that the names used by the Minecraft server are different
from those used by wiki.vg. The packets used by the Minecraft server follow the naming scheme `Packet[Login/Play][In/Out][packet name]`.
I recommend using wiki.vg to find out what a packet does and decompiling a Minecraft server JAR to see what methods and fields each packet
has. You can also use SimplePacket's packet wrappers that will be covered at a later point in this documentation.  
  
Example code:  

    public class My1337Listener implements InboundPacketListener<PacketPlayOutChat> {
        
        public void handleInbound(PacketEvent<PacketPlayOutChat> e) {
            //do something with the packet
        }
       
    }