I'm thinking about the different possibilities for the design of multiple inputs and sends.

* Tracks are Voices
  * There is always a currently-selected track, which the looper's input will be sent through -- i.e. we send the input directly to this track's sends. 
  * Allows some advance set-up of effects, e.g. I might dial in a good drum effects chain, and a good singing effects chain on another track, etc.  But this is a bit rigid, and if I wanted six tracks of singing I might not be prepared for it.
  * This seems to imply that each track has a pre-set input to record from -- keys, vocal, or both.  But wait -- then there are two active tracks.  Otherwise the effects chain would have to apply to both the keyboard as well as the vocal, which is probably not good.  I want the keyboard dry most of the time I think.
  * Seems impossible or complex to record simultaneously vocal and keyboard on to separate tracks.  I don't care too much about that though.
  * Two active tracks might actually make all of this work.  Each track has a setting for which input to record from, and each input has its own active track.  I could set up the left four tracks to be vocal, right four to be keys, or something like that.  Might be tricky when I suddenly need another vocal track and I only have keyboard tracks left.  Maybe that's when I whip out a second page?  
* Sends are an effects box
  * The send dials *primarily* affect the active inputs (maybe set up so that sends 1-6 are for voice and 7-8 are for keys or smth).  Loops are recorded post-fx.
  * Or possibly loops are recorded pre-fx but the send configuration is saved to the track (loop?) when recording is done, and then there is some mode to mess with things post-hoc. 
    * What happens if I record a clip into a track with existing fx config?  Does it wipe it out?  Are effects per-clip (that seems like overkill and a pain to manage)?
  * In the case above of sends 1-6 for vocal and 7-8 for keys, what happens when I crank send 1 on a keys loop?  It probably shouldn't affect it, if we're trying to be consistent.  But that means loops are multi-track (or keep track of which track they come from).
* Looper only
  * The input is never sent to the sends or the output -- the host is responsible for that.
  * Effects are only applied to an existing loop.  More like lay-down then tweak.  Effect control for the mains would have to be programmed separately. Yuck.