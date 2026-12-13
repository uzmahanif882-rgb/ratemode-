Rate Mod (Fabric 1.21.11, client-side)

Build:
  1. JDK 21 install karo.
  2. Is folder mein: gradle wrapper   (ya Fabric template se gradlew copy karo)
  3. ./gradlew build
  4. build/libs/ratemod-1.0.0.jar ko .minecraft/mods mein daalo (Fabric API ke sath).

Use: game mein /rate 10  -> aap ka game 10 tick/sec pe chalega, server normal.
     /rate 20 -> normal.

Agar versions error dein to gradle.properties ke versions https://fabricmc.net/develop se update karo.

v1.1: Dusre players/mobs ki movement bhi slow dikhti hai (server packets time-dilate hote hain).
Note: /rate 20 karne par pending packets ek saath release hote hain (halka sa jump).
