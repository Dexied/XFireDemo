# XFire Demo

XFire is a multithreaded fire system for Unreal Engine 5.9. Spawn a campfire, aim a stream of flames or scatter fire around an explosion.

[Get XFire on Fab](https://www.fab.com/listings/7f9f7520-78cb-416f-b1dc-fb34c4e472c5) · [Video](https://youtu.be/vweS-ezFutk) · [Documentation](https://docs.google.com/presentation/d/1S869LWQfMrnk2RCOaTo89CfiK7V9N6sPNmd4KlfAMu0/edit?usp=sharing) · [Discord](https://discord.gg/mqV52Qf)

![XFire fire system](docs/XFire.jpg)

## Run the demo

1. Install **XFire** for Unreal Engine 5.9. The plugin is available separately on Fab.
2. Open `XFireDemo.uproject` and rebuild the project modules if prompted.
3. Press **Play** in `XFireDemo/Maps/FirstPersonExampleMap`. Click the left mouse button to fire.

## Spawn your first fire in Blueprints

Open `XFireDemo/Blueprints/BP_Campfire` to see the setup, or follow these steps in your own Actor Blueprint.

1. From **BeginPlay**, call **Spawn Single Fire Instance** on the **XFire World Subsystem**.
2. Set the instance class to **XFireInstance**, select `DA_XFireData_01` as the fire data and connect **Get Actor Location** to the spawn location.
3. Connect **Make XFire Settings**. Set **Max Life Time** to `5` seconds and **Max Scale** to `1`. Save the returned instance if you want to put it out early.

To use your own effects, duplicate `DA_XFireData_01` and assign a Niagara or Cascade system and an optional sound. The lifetime curve controls flame size, volume, damage and the size of the damage area. By default, fire stays at full intensity for 90% of its lifetime, then fades to zero.

## Damage and extinguishing

Add **Pawn** to **Damage Object Types** to target characters. On the character, add **XFire Interface** in **Class Settings** and implement **Apply XFire Damage**. Subtract **Current Damage** from health each time the event fires. **Max Damage Interval** sets the time between checks in seconds.

To put out one fire, pass the saved instance to **Destroy Fire Instance** on the subsystem. To extinguish several fires, call **Destroy Fire Instances in Location** with the impact point and a position tolerance.

## Blueprint examples

Find these examples in [Content/XFireDemo/Blueprints](Content/XFireDemo/Blueprints).

| Blueprint | What to look for |
| --- | --- |
| `BP_DirectionalyFireSpawner` | Aim a cone of fire and adjust its length and angle. |
| `BP_FireProjectile` | Scatter flames around a projectile impact. |
| `BP_RedBarrel` | Respond to fire damage and trigger an explosion. |
| `BP_AntifireProjectile` | Find nearby fire instances at the impact point. |
