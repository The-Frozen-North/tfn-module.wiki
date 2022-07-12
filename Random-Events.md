Adding a random event is pretty simple. The first thing you need to do is look at an area's variables and append the amount of random events.

![](https://i.imgur.com/dQLZVzY.png)

Here is "Beggar's Nest - Great Graveyard". As you can see, there are three events: [eve_militia](https://github.com/b5635/the-frozen-north/blob/master/src/nss/eve_militia.nss), [eve_paladin](https://github.com/b5635/the-frozen-north/blob/master/src/nss/eve_paladin.nss), [eve_ghoul](https://github.com/b5635/the-frozen-north/blob/master/src/nss/eve_ghoul.nss), [eve_wilderness](https://github.com/b5635/the-frozen-north/blob/master/src/nss/eve_wilderness.nss), and [eve_ranger](https://github.com/b5635/the-frozen-north/blob/master/src/nss/eve_ranger.nss).

There's a 1 in 3 chance of a random event occuring in an area. When that occurs, it will randomly select one of those events. The script is then executed on one of the randomly selected "EVENT_WP" waypoints in the area.

Below is a screenshot of a few "EVENT_WP" waypoints in the area.

![](https://i.imgur.com/ThiODTG.png)