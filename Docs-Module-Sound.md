# Sound

## Properties

Property | Description
--: | ---
**type** | The flobtive's description type. | **readonly**

## Event Summary

Event | Description
--: | ---
**onError()** | Handler for all sound errors.

## Method Summary

Method | Description
--: | ---
**create()** | Loads the specified audio clip and adds it to the library.
**duplicate()** | Duplicates the specified audio clip and adds it to the library.
**getLoop()** | Gets the loop property of the specified audio clip.
**getTime()** | Gets the current time of the specified audio clip.
**getVolume()** | Gets the master volume, or the volume of the specified audio clip.
**goBackward()** | Carries the specified audio clip's current time backwards by a specified amount of seconts.
**goForward()** | Carries the specified audio clip's current time forwards by a specified amount of seconts.
**isMuted()** | Evaluate whether the specified audio clip is muted.
**isPaused()** | Evaluate whether the specified audio clip is paused.
**mute()** | Mute the specified audio clip.
**pause()** | Pauses the specified audio clip.
**play()** | Starts or resumes the playing of the specified audio clip.
**playClone()** | Create and play a unique instance of the specified audio clip. <br /> Is automatically deleted when ended.
**playLoop()** | Plays the specified audio clip on loop. <br /> Sets audio clip's loop to true.
**playOnce()** | Resets current time and plays the specified audio clip once. <br /> Sets audio clip's loop to false.
**remove()** | Unloads the specified audio clip and removes it from the library.
**restart()** | Restarts the specified audio clip.
**setLoop()** | Sets the loop property of the specified audio clip.
**setTime()** | Sets the current time of the specified audio clip.
**setVolume()** | Sets the master volume, or the volume of the specified audio clip.
**stop()** | Resets current time and stops the playing of the specified audio clip.
**unmute()** | Unmute the specified audio clip.

## Methods

\**(Working Draft)*