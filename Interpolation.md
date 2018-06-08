Clients send **flight state updates** (throttle, trims, etc) and **position updates** at a interval specified in a server setting called 

```XML
<VesselUpdatesMsInterval>50</VesselUpdatesMsInterval>
<SecondaryVesselUpdatesMsInterval>150</SecondaryVesselUpdatesMsInterval>
```
Defined in the `Config/IntervalSettings.xml` file

Whenever there are vessels in load distance or someone spectates a vessel the first interval is used, otherwise we use the second value.

---

If we just draw the vessel whenever we receive an update, you would see the other vessels jumping around at the rate specified above.

To solve this we use a technique called **interpolation**. What we do is basically store the updates we receive and replay them after some seconds. This way we can draw the vessel **between** the positions we've received.

If you want to learn more about it here is an explaining [video](https://www.youtube.com/watch?v=6EwaW2iz4iA&t=120s) and some documents [here](http://www.gabrielgambetta.com/entity-interpolation.html) and [here](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking#Entity_interpolation)
---

The amount of time that we wait to draw the other player vessels can be configured in the settings here:

![Initial state](../blob/master/Documentation/Interpolation/offset_setting.png?raw=true)

By default, the value is 1500ms

There are some things you must be careful about it tough! If you, your friends and the server have a good internet connection you can lower it down but if you lower it down too much you may see jittering as LMP doesn't have positions in the queue to interpolate against!

There are some tricks to find the sweet spot tough. To do so, get a [**debug**](./How-to-get-the-latest-version-of-LMP) build and while in flight open: `Debug button -> Display interpolation statistics`

![Initial state](../blob/master/Documentation/Interpolation/interpolation_data.png?raw=true)

- Cached: The amount of messages that are cached in order to reuse them and avoid memory leaks
- ad1dcb15: First part of the GUID of a vessel ID. (You can see the vessel id's in the "Locks" menu)
- 8: This is the number of positions that I have in my queue. If its 0 it means that I'm interpolating too fast and I should increase the interpolation factor. If it's very big, I can decrease it without issues.
CAUTION! Bear in mind that you should always test this when vessels are far away (so the SecondaryVesselUpdatesMsInterval is used) as if they are close the interval will be `VesselUpdatesMsInterval` and you may lower the offset too much!
- Dur: Duration of the interpolation. In this example is 160ms and it makes total sense as the vessel is far away and the 
SecondaryVesselUpdatesMsInterval is set to 150ms.
- TimeDiff: This is the time difference between when the player sent the message and when we start to interpolate with it.
This value must be similar to what you have in the **interpolation factor** (1500ms in my case)
- T+ This is the time **correction** that is being applied. If the TimeDiff is too different from the **interpolation factor** a correction will be applied to make the interpolation last longer or shorter. This value speciy that correction in milliseconds
- Perc: The percentage of this interpolation. If this value increases above 100% it will mean that you are **extrapolating** as you don't have messages in the queue!

---

