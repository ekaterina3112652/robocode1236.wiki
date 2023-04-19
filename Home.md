> > > > Welcome to the robocode1236 wiki!

# **Design Objectives** for the Robocode project:

The main aim of the Robocode is to win in a battle against any enemy. To do so, we need to consider several aspects of the game: tanks move on the field and fire at enemies. They also can be hit with enemies’ fire, as well as reach walls or corners.

## The standard functions are:
* public void run()
* public void onScannedRobot(ScannedRobotEvent e)
* public void onHitByBullet(HitByBulletEvent e)
* public void onHitWall(HitWallEvent e)
Nevertheless, our robot should override the standard run() function to have less predictable movements.
Also, it should have other functions to enhance its performance and winning chances.

## Ideal behaviors to implement:
The ideal behavior is to fire enemies, when detected. Thus, we need the radar to constantly look for enemies. Another problem that may arise is that the bullet needs to reach the enemy, so we need to take into consideration their spot and further movements. At the same time, we do not want to be easily spotted by the radars of our enemies. Therefore, we need to move from their attacks and not to remain on the same spot for too long. Our robot’s behavior should adjust to the current situation and enemy’s design and specification.

## Winning strategy:
Our strategy is to move in less predictable way, which would make it harder for our enemies to hit us, as well as to calculate our further movements. We also plan at aiming at our enemies’ movement trajectory, not at the spot they were detected at. Another priority of no less importance is to stay alive. To do so, we need to keep moving and use defensive mechanisms.

There is no guaranteed strategy to win in Robocode, as victory depends on the enemy’s design and strategy too, which at the moment we don’t know. Nevertheless, following the general rules and described above strategy we can increase our chances of winning.

# Break down the strategy into smaller pieces:
1. Decide on the robot design (robot type, weapons and upgrades).
2. Optimise robot’s movements:
> a. Keep him moving all the time to make him harder to hit
> b. Use both random and patterned movements to avoid being predictable
> c. If possible, adjust movements according to the opponent’s strategy and specifications
3. Find best targeting strategy:
> a. Try out different targeting algorithms
> b. Predict opponent’s future movements to aim at where they would be, not where they are at the moment of detection
> c. Ideally, to use weapons that are better against enemy’s robot type
4. Find best survival strategy:
> a. Prioritise staying alive
> b. Use movements and defence
> c. Enhance robot’s survivability (robot’s design)
5. Continuously test and refine design and strategy to find winning combination.

# How to implement these pieces (at a high level)
1. Design:
> a. Use instance variables to store information about robot’s weapons, movement patters, and etc.
> b. Use methods provided by the API.
2. Movements:
> a. Override the run() method to specify robot’s behaviour.
> b. Create more specific movements methods (turn right, turn left, move forward, etc.).
> c. Calculate the boundaries of the battlefield to adjust the movements.
3. Targeting:
> a. Detect opponents within range.
> b. Aim guns at opponents.
> c. Calculate opponent’s location and aim at them.
4. Survival:
> a. Detect when the robot is hit by bullet. b. Move to avoid taking further damage.
5. Adaptability:
> a. Store information about enemy’s movements, weapons, and etc.
> b. Use if else/switch statements to adjust robot’s behaviour according to opponent’s actions.
6. Test and refine the code.

## Description of functionality:
* onScannedRobot(ScannedRobotEvent e) – detect opponent within range
* onHitByBullet(HitByBulletEvent e) – detect when the robot has been hit
* onHitWall(HitWallEvent e) – detect when the robot reaches the wall
* moveAhead(), turnLeft(), turnRight() – move around battlefield
* battlefieldWidth(), battlefieldHeight() – calculate the boundaries of the field
* getSpeed(), getHeading() – calculate current speed and direction
* turnGunRight(), turnGunLeft() – aim gun at the opponent
* getDistance() – calculate opponent’s location
* moveBack(), turnRight(), turnLeft() – avoid taking further damage after being hit