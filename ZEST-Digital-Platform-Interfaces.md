The data exchange within the ZEST digital platform happens between the main entities as presented in the picture below. The message exchange sequence utilizes the following interfaces:

1. **Bioreactor - PLC** - sensory signals are sent to PLC and command signals are sent to the actuators of the bioreactor.
2. **PLC – BioPC** - this is OPC UA based interface for direct transfer of sensory data and control commands.
3. **BioPC – ZEST Data Management Platform** - this is NGSI-LD based interface realized in publish-subscribe manner with the help of Orion Context broker.
4. **ZEST Data Management Platform – Digital Models and AI decision support services** - this is internal API for exchange of data between the Orion Context Broker and the data-based models.

<img width="1213" height="1337" alt="sq" src="https://github.com/user-attachments/assets/ed7beaf3-132c-4505-b2f3-187a84da32eb" />
