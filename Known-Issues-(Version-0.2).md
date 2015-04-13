This page contains obsolete information and kept for history.

***


####Moving call to speaker when the number is still dialled

If the call is started and put on speaker before the other party takes the call, the call remains on speaker during dialing tones but goes back to earpiece as soon as the other party takes the call, although the speaker icon remains highlit. 

**Solution**

Update to later version

**Workaround**

Tap on the speaker icon twice to get it back to speaker *or* move the call to speaker after the other party takes the call.

####Switching from loudspeaker to earpiece may cause 500ms lack in the recording (doesn't affect the call itself)

This is due to asynchronous nature of PulseAudio events and internals of call recording process. It just needs some time to decide if the sound card really should go to other mode.

**Solution**

Update to later version

**Workaround**

None. Should be treated more as a feature. The 500ms switch time may change to lower values in future based on user experience.

####The other party is not recorded if the call is on headphones or bluetooth

Unfortunately this feature is still WIP.

**Solution**

Update to later version

**Workaround**

None. Do not reroute calls except to loudspeaker, if possible.

**There has been a report on TMO that BT switching works fine and the call gets recorded**
