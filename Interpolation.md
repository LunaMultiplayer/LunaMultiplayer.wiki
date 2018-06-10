### Introduction

Clients send **flight state updates** (throttle, trims, etc) and **position updates** at a interval specified in a server setting called 

```XML
<VesselUpdatesMsInterval>50</VesselUpdatesMsInterval>
<SecondaryVesselUpdatesMsInterval>150</SecondaryVesselUpdatesMsInterval>
```
Defined in the `Config/IntervalSettings.xml` file

Whenever there are vessels in load distance (less than 20km away) or someone spectates a vessel the `VesselUpdatesMsInterval` is used, otherwise we use the `SecondaryVesselUpdatesMsInterval` interval.

---

### Interpolation

If we just draw the vessel whenever we receive an update, you would see the other vessels jumping around at the rates specified above.

To solve this we use a technique called **interpolation**. What we do is basically store the updates we receive and replay them after some seconds. This way we can draw the vessel **between** the positions we've received on every frame and draw a smooth movement between them.

If you want to learn more about it here is an explaining [video](https://www.youtube.com/watch?v=6EwaW2iz4iA&t=120s) and some documents [here](http://www.gabrielgambetta.com/entity-interpolation.html) and [here](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking#Entity_interpolation)

---

### Interpolation offset

The amount of time **that we wait to draw** the other player vessels can be configured in the settings here:

![Initial state](../blob/master/Documentation/Interpolation/offset_setting.png?raw=true)

By default, the value is 1500ms

There are some things you must be careful about it tough! If you, your friends and the server have a good internet connection you can lower it down but if you lower it down too much you may see jittering as LMP doesn't have positions in the queue to interpolate against!

Whenever you connect to a server a "safety" offset will be set in case you have a lower value than `SecondaryVesselUpdatesMsInterval * 4`. This is just to be safe and it won't be saved (when you restart KSP you'll have the value you had before) but it's just to avoid complaints as it doesn't make sense to have a offset value lower than the server's `SecondaryVesselUpdatesMsInterval`

---

### Best interpolation offset value

There are some tricks to find the sweet spot if you're very picky and 1500ms is too much for you ;)

To do so, get a [**debug**](./How-to-get-the-latest-version-of-LMP) build and while in flight open: `Debug button -> Display interpolation statistics`

![Initial state](../blob/master/Documentation/Interpolation/interpolation_data.png?raw=true)

The most important field is the one just after `ad1dcb15` but here is a complete list of fields:

- Cached: The amount of messages that are cached in order to reuse them and avoid memory leaks
- 34b250b5-514f-456e-a068-57ff973a8039: Vessel ID. (You can see the vessel id's and vessel name in the "Locks" menu)
- Amt: **Important!** This is the number of positions that we have in the queue. If it is 0 **it means that you're interpolating too fast and you should increase the interpolation factor**. If it's very big, you can decrease it to be more in sync with the other players and not so back in time.
CAUTION! Bear in mind that you should always test this when vessels are far away (so the SecondaryVesselUpdatesMsInterval is used) as if they are close the interval will be `VesselUpdatesMsInterval` and you may lower the offset too much!
That's the worst case scenario as you're gonna receive updates less frequently if they are far and if you have a good number of updates in the queue while they are far, when they get closer you're going to have even more updates.
- Dur: Duration of the interpolation. In this example is 140ms and it makes total sense as the vessel is far away and the 
SecondaryVesselUpdatesMsInterval is set to 150ms.
- TimeDiff: This is the time difference between when the player sent the message and when we start to interpolate with it.
This value must be similar to what you have in the **interpolation factor** setting (1500ms in my case)
- T+: This is the time **correction** that is being applied. If the `TimeDiff` is too different from the **interpolation factor** a correction will be applied to make the interpolation last longer or shorter. This value shows the value of that correction in milliseconds
- Perc: The percentage of this interpolation. If this value increases above 100% it means that you are **extrapolating** as you don't have messages in the queue!

---

### Warping

Whenever a player warps, he will send it's position and you will just store them in your queue. Bear in mind that if he's very advanced in the future you may receive a lot of messages so your memory might end up leaking after several hours. Each packet is about 50 bytes

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Interpolation?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)