# Editing Material Requirements Calculations

This is where I'm going to explain/show my work on how I calculate the materials I want for various structures. These values can be changed by changing the config, but these are my recommended defaults.

---
### Design of structure
There are multiple ways to create a Dyson sphere. I think that using [mirrors to reflect the light](https://www.youtube.com/watch?v=pP44EPBMb8A) to a central collecting system makes the most sense. It also fits in with our structure of generating no power at stage 0, but then increasing amounts of power as construction increases into stage 1.

### Preliminary Values
The surface area of a sphere is 
<img src='https://latex.codecogs.com/gif.latex?A%20%3D%204%5Cpi%20r%5E2' />.

Our minimum distance for creating a Dyson Sphere is `45e6km`, or 45 million km, which is about at Mercury's orbit.

Given that, the surface area of the minimum Dyson sphere is <img src='https://latex.codecogs.com/gif.latex?4%20*%20%5Cpi%20*%20%28456%20%5Ctext%7B%20km%7D%29%5E2%20%3D%202.544%20*%2010%5E%7B22%7D%20m%5E2' />

### Mirrors
Our model has large mirrors that are extremely thin, attempting to reflect light as much as possible. The mirror needs basic rotational stationkeeping, so it needs a small RCS of some kind.

We will make our mirror satellites a square kilometer. 

Dividing the surface area of our sphere (which is really a swarm) by 1km<sup>2</sup> gives us <img src='https://latex.codecogs.com/gif.latex?%5Cfrac%7B2.544e22%20m%5E2%7D%7B1000%20m%5E2%20%7D%20%3D%202.544*10%5E%7B16%7D' /> mirrors.

If we stretch one block of glass (1 m<sup>3</sup>) to 1km on length and width, the height becomes <img src='https://latex.codecogs.com/gif.latex?1m%5E3/%281000m*1000m%29%3D0.000001m' />.  
This equates to 0.001 mm. A probably minimum amount of width for a satellite of this size would be 1mm, which means we need 1000 glass blocks to reach 1km x 1km x 1mm worth of glass.

We'll add 10 iron, redstone, and 5 copper for satellite casing, power, and wiring per satellite.

Multiplying all that out we get 
* <img src='https://latex.codecogs.com/gif.latex?2.544%20*%2010%5E%7B16%7D%20*%201000%20%3D%202.544%20*%2010%5E%7B20%7D' /> glass
* <img src='https://latex.codecogs.com/gif.latex?2.544%20*%2010%5E%7B16%7D%20*%2010%20%3D%202.544%20*%2010%5E%7B18%7D' /> iron and redstone
* <img src='https://latex.codecogs.com/gif.latex?2.544%20*%2010%5E%7B16%7D%20*%205%20%3D%201.272%20*%2010%5E%7B18%7D' /> copper

For fully surrounding the sun in a sphere of mirrors.

Now obviously, these values are *far* beyond the maximum value for an int.

Obviously these 'more realistic' values are entirely too large. Nobody would ever be able to generate over 2 billion of the required resources normally. For the future, values that are this large are actually acceptable, since moon or planet miners are planned, which could easily generate this many resources.

But since those features aren't in place yet, I'm going to decrease all required resources by a factor of 'a fuckload' and set them to the following:
* 1e8 (100,000,000) glass
* 1e6 (1,000,000) iron and redstone
* 5e5 (500,000) copper

I was going to switch the data type from int to long, but then I found out that Forge's annotation configs don't support Long as a primitive for some reason. So it's just gonna stay an int for now.

## Solar Collection Station
There will be a solar collection station in geosynchronous orbit around the Overworld to collect the sunlight being sent from the swarm and converting it into power.
[This website](https://news.energysage.com/what-are-solar-panels-made-of-list-of-solar-pv-materials/) gives a list of solar components that I've narrowed down to:
* Sand (silicon)
* Aluminum
* Glass
* Copper (wiring)

For now I don't have any real good idea of how large this thing would be or how durable it would have to be to theoretically contain the entire energy output of the sun (I haven't done the thermodynamic calculations yet) but I'm going to bet it needs to be really dense and large.

Therefore, I am going to create values for now based on a theoretical model that's 10km across
* Sand: 1e7 (10,000,000)
* Aluminum: 1e6 (1,000,000)
* Glass: 1e7 (10,000,000)
* Copper: 1e6 (1,000,000)