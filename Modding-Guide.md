<h3 style="text-align: center;">Making a Mod with SampPhysics</h3>
<p style="text-align: center;"><strong>Minecraft 26.1.2, 26.2 &amp; 26.3</strong> / Fabric / Java 25</p>
<p style="text-align: center;"><span style="font-size: 18px; color: #f16436;"><strong>Pods · Forces · Joints · Events · A Example</strong></span></p>

<blockquote style="border-left: 4px solid #f16436; background-color: rgba(241, 100, 54, 0.1); padding: 8px 14px; margin: 12px 0;">
<p style="margin: 0;"><strong>This is version 0.1.0, the first public version.</strong> Class and method names can still change before 1.0. When they do, the changelog will say so!</p>
</blockquote>

<p>SampPhysics is the physics engine behind SampCoasters' carts, balloons and rivets. It turns builds into <strong>pods</strong>, which are groups of real blocks that move, fall, collide, float and get saved as one thing.</p>
<p>This guide is for people who already know Fabric modding and for people who are just learning. It covers what the pieces are called, how to make a pod, push it, join it to things, and what the engine does for you. :)</p>

<h2>Before You Start</h2>
<ul>
<li><strong>Only <code>dev.samp.sampphysics.engine</code> is live!</strong></li>
<ul>
<li>The jar also has the packages <code>dev.samp.sampphysics.api</code>, <code>dev.samp.sampphysics.internal</code> and <code>dev.samp.sampphysics.client</code>. These will be activated in a future version but will not work is called! so do not call them!</li>
</ul>
<li>There's one jar per Minecraft version (<code>sampphysics-0.1.0+mc26.2.jar</code> and so on). The classes in this guide are the same in all three.</li>
<li>Mods may use SampPhysics as a dependency. The exact terms are in the licence file that ships with it.</li>
</ul>

<h2>Words</h2>
<ul>
<li><strong>Pod:</strong> a build that moves on its own. On the server it's a <code>SimulatedPod</code>, on the client a <code>DrawnPod</code>. Both extend <code>Pod</code>.</li>
<li><strong>Zone:</strong> the stretch of real chunks a pod's blocks live in. Every pod has exactly one, <code>pod.homeZone()</code>.</li>
<li><strong>Pose:</strong> where a pod is and how it's turned (<code>BodyPose</code>).</li>
<li><strong>Grid:</strong> one per dimension, holding every loaded pod of that level (<code>PodGrid</code>).</li>
<li><strong>Parked:</strong> a pod whose chunks unloaded. It's saved and taken out of the world until they load again.</li>
<li><strong>Substep:</strong> the physics runs several small steps per game tick. Each one is a substep.</li>
</ul>

<h2>Coordinates (the one thing to get right!)</h2>
<p>A pod's blocks are not where you see them. They sit in its zone, a block area far out in the same dimension, and the pod's pose says where that area shows up in the world.</p>
<ul>
<li>Zones are laid out in a grid that starts at x = 20,480,000 and z = 20,480,000 (<code>PodGrid.DEFAULT_CORNER</code>, counted in zones). Each zone is 2048 x 2048 blocks (128 x 128 chunks). A dimension has room for 128 x 128 = 16,384 zones, loaded and saved pods together.</li>
<li><strong>Zone coordinates</strong> are ordinary block coordinates in that area. <code>level.getBlockState(zonePos)</code>, <code>level.setBlock(zonePos, ...)</code>, block entities, block ticks and redstone all work there like anywhere else.</li>
<li><strong>Anything running on a pod sees zone coordinates:</strong> a block entity's <code>getBlockPos()</code>, a block's tick, a command block's position.</li>
<li><strong>A raycast that hits a pod returns zone coordinates</strong>, both <code>getBlockPos()</code> and <code>getLocation()</code>.</li>
</ul>
<p>Converting, with <code>BodyPose pose = pod.actualPose()</code>:</p>
<table>
<thead><tr><th>You have</th><th>You want</th><th>Use</th></tr></thead>
<tbody>
<tr><td>a position in the zone</td><td>where it is in the world</td><td><code>pose.transformPosition(v)</code></td></tr>
<tr><td>a world position</td><td>the matching zone position</td><td><code>pose.positionToLocal(v)</code></td></tr>
<tr><td>a direction along the pod's own axes</td><td>the world direction</td><td><code>pose.normalToWorld(v)</code></td></tr>
<tr><td>a world direction</td><td>the pod's own axes</td><td><code>pose.normalToLocal(v)</code></td></tr>
<tr><td>any position, zone or world</td><td>the world position</td><td><code>Engine.TOOLKIT.toWorldSpace(level, v)</code></td></tr>
<tr><td>a chunk</td><td>whether it's part of the zone grid</td><td><code>Engine.TOOLKIT.isZoneChunk(level, chunkX, chunkZ)</code></td></tr>
</tbody>
</table>
<ul>
<li>Each of the four pose methods comes twice: with a <code>Vec3</code> (returns a new <code>Vec3</code>) and with a JOML <code>Vector3d</code> (changes the vector you pass, or writes into a second one you give it).</li>
<li><code>pose.toMatrix(new Matrix4d())</code> gives the whole zone-to-world transform as one matrix.</li>
<li>The pose's <code>position()</code> is the world position of its <code>turningPoint()</code>, and the turning point is the pod's centre of mass in zone coordinates. <code>attitude()</code> is the turn, a JOML <code>Quaterniond</code>. The engine keeps these in step when blocks are added or removed.</li>
<li>On the client, use <code>drawnPod.shownPose(partialTick)</code> for anything you draw. <code>actualPose()</code> is the latest pose from the server.</li>
<li><code>zone.centeredAccess()</code> gives a small level view where 0 0 0 is the zone's <code>middleBlock()</code>. It has <code>getBlockState</code>, <code>setBlock</code>, <code>getBlockEntity</code>, <code>destroyBlock</code> and friends. Positions in those coordinates are the safe ones to store (see Saving).</li>
</ul>

<h2>Setting Up</h2>
<p><strong>fabric.mod.json:</strong> depend on <code>sampphysics</code>.</p>
<pre><code>"depends": {
  "sampphysics": "&gt;=0.1.0"
}</code></pre>
<p><strong>build.gradle:</strong> there's no maven repository, so put the jar for your Minecraft version in your project and point at it.</p>
<pre><code>dependencies {
    compileOnly files("libs/sampphysics-0.1.0+mc26.2.jar")
    runtimeOnly files("libs/sampphysics-0.1.0+mc26.2.jar")
}</code></pre>
<ul>
<li><code>compileOnly</code> is what SampCoasters uses. <code>runtimeOnly</code> only matters if you start the game from your dev setup.</li>
<li>SampCoasters also ships SampPhysics inside its own jar (<code>META-INF/jars</code>, plus a <code>jars</code> entry in its <code>fabric.mod.json</code>). Whether you may do that is up to the licence file.</li>
<li><strong>Both sides need it!</strong> The server makes and simulates the pods, players' games need SampPhysics to receive and show them, and both sides register the same command argument and player attributes. Install it on the server and on every player's game.</li>
<li><strong>Start it first.</strong> Fabric doesn't promise which mod's initializer runs first, so call <code>FabricEntry.ensureStarted()</code> before anything else that touches SampPhysics. Calling it more than once is fine, SampCoasters does the same.</li>
</ul>
<pre><code>import dev.samp.sampphysics.engine.loader.fabric.FabricEntry;

@Override
public void onInitialize() {
    FabricEntry.ensureStarted();
}</code></pre>

<h2>The Main Pieces</h2>
<p>All of these are under <code>dev.samp.sampphysics.engine</code>.</p>
<table>
<thead><tr><th>What</th><th>Class</th><th>How you get it</th></tr></thead>
<tbody>
<tr><td>Find pods, convert positions</td><td><code>EngineToolkit</code></td><td><code>Engine.TOOLKIT</code></td></tr>
<tr><td>Every pod of one level</td><td><code>pod.grid.PodGrid</code>, <code>ServerPodGrid</code>, <code>ClientPodGrid</code></td><td><code>PodGrid.forLevel(level)</code></td></tr>
<tr><td>One pod</td><td><code>pod.Pod</code>, <code>pod.SimulatedPod</code> (server), <code>pod.DrawnPod</code> (client)</td><td>from the grid or the toolkit</td></tr>
<tr><td>Its blocks</td><td><code>pod.zone.Zone</code>, <code>ServerZone</code>, <code>ClientZone</code></td><td><code>pod.homeZone()</code></td></tr>
<tr><td>Where it is</td><td><code>core.geometry.BodyPose</code> (read-only view: <code>BodyPosec</code>)</td><td><code>pod.actualPose()</code></td></tr>
<tr><td>Physics of one level</td><td><code>pod.tick.PodPhysics</code></td><td><code>PodPhysics.get(level)</code>, <code>PodPhysics.requireFor(level)</code>, <code>serverGrid.podPhysics()</code></td></tr>
<tr><td>Push one pod</td><td><code>simulation.bodies.BodyControls</code></td><td><code>BodyControls.of(pod)</code></td></tr>
<tr><td>Joints, waking, teleporting</td><td><code>simulation.Backend</code></td><td><code>podPhysics.getPhysicsBackend()</code></td></tr>
<tr><td>Turn blocks into a pod</td><td><code>pod.build.PodAssembler</code></td><td>static methods</td></tr>
</tbody>
</table>
<p><code>PodGrid.forLevel</code> has three versions: a <code>ServerLevel</code> gives a <code>ServerPodGrid</code>, a <code>ClientLevel</code> gives a <code>ClientPodGrid</code>, and a plain <code>Level</code> gives a <code>PodGrid</code>. Keep the <code>ClientLevel</code> one, <code>ClientPodGrid</code> and <code>DrawnPod</code> in client-only code.</p>

<h2>Finding Pods</h2>
<pre><code>ServerPodGrid pods = PodGrid.forLevel(serverLevel);

if (pods.owningPod(savedId) instanceof SimulatedPod pod) { /* by UUID; null while it isn't loaded */ }

for (SimulatedPod pod : pods.allPods()) { /* every loaded pod of this level */ }

Pod owner = Engine.TOOLKIT.ownerOf(level, zonePos);   // whose zone holds this BlockPos (Vec3, ChunkPos... work too)
Pod mine  = Engine.TOOLKIT.ownerOf(blockEntity);      // the pod a block entity is on, or null
Pod under = Engine.TOOLKIT.carryingPod(entity);       // the pod an entity stands on or rides on, or null</code></pre>
<ul>
<li><code>pod.lastingId()</code> is the pod's UUID. It stays the same across saves and loads. Keep the UUID, not the pod object (see Saving).</li>
<li><code>pod.getName()</code> is null unless a mod called <code>pod.changeName(...)</code>. Names are saved and sent to players.</li>
<li>On the client the same <code>ownerOf</code> calls work with the client level, and <code>Engine.TOOLKIT.clientOwnerOf(...)</code> does it for the current client level and hands back a <code>DrawnPod</code>.</li>
</ul>
<p><strong>Is there a pod block at this world position?</strong> Ask the pods whose world box covers it, then look in their zone:</p>
<pre><code>for (Pod pod : Engine.TOOLKIT.overlappingPods(level, new Box3d(worldPos))) {
    BlockPos inZone = BlockPos.containing(pod.actualPose().positionToLocal(Vec3.atCenterOf(worldPos)));
    if (!level.getBlockState(inZone).isAir()) {
        // this pod has a block at worldPos
    }
}</code></pre>

<h2>Making a Pod</h2>
<p><strong>From blocks that are already in the world</strong></p>
<pre><code>PodAssembler.ConnectedBlocks found = PodAssembler.findConnectedBlocks(seed, serverLevel, 4096, null);
if (found.verdict() == PodAssembler.ConnectedBlocks.State.SUCCESS) {
    SimulatedPod pod = PodAssembler.assemblePod(serverLevel, seed, found.blocks(), found.enclosingBox());
}</code></pre>
<ul>
<li><code>findConnectedBlocks(seed, level, most, test)</code> walks from <code>seed</code> through every non-air block that touches by a face or an edge. It stops with <code>TOO_MANY_BLOCKS</code> after <code>most</code> blocks and gives <code>NO_BLOCKS</code> if the seed is air.</li>
<li>Without a test it will happily take the ground too! The last parameter is an optional <code>PodAssembler.ConnectionTest</code>: <code>(from, fromState, to, toState, side) -&gt; boolean</code> decides whether a neighbour joins (<code>side</code> is null for edge neighbours). The worked example at the bottom uses one.</li>
<li>Every <code>State</code> has a <code>messageKey</code> with a ready message ("Made a pod out of %s connected blocks", ...).</li>
<li><code>assemblePod(level, pivot, blocks, box)</code> moves the blocks, their block entities and whatever hangs on them (item frames, paintings) into a new zone and returns the pod. It starts at rest, exactly where the blocks were, and the old spots become air without drops.</li>
<li>The pivot block lands on the zone's <code>middleBlock()</code>, so 0 0 0 in <code>centeredAccess()</code> is the pivot block.</li>
<li><code>box</code> should cover all the blocks. It's where <code>assemblePod</code> looks for item frames, paintings and remembered player spots to carry along. Use <code>found.enclosingBox()</code>, or <code>Box3i.from(blocks)</code> for your own list.</li>
<li>If the pivot is inside another pod, the new pod is cut out of that one and starts with its speed.</li>
</ul>
<p><strong>From nothing</strong></p>
<pre><code>ServerPodGrid pods = PodGrid.forLevel(serverLevel);
BodyPose start = new BodyPose();
start.position().set(x, y, z);                              // the first block's centre ends up here
SimulatedPod pod = (SimulatedPod) pods.addNewPod(start);
Zone zone = pod.homeZone();
zone.createEmptyChunk(zone.middleChunk());

CenteredZoneAccess blocks = zone.centeredAccess();          // 0 0 0 = zone.middleBlock()
if (!blocks.setBlock(BlockPos.ZERO, Blocks.OAK_PLANKS.defaultBlockState(), 3)) {
    pod.markForRemoval();
}
blocks.setBlock(new BlockPos(1, 0, 0), Blocks.OAK_PLANKS.defaultBlockState(), 3);

pod.refreshBounds();
pod.catchUpLastBounds();</code></pre>
<ul>
<li><code>addNewPod</code> throws <code>IllegalStateException</code> when all 16,384 zones of the dimension are taken.</li>
<li>A new zone has no chunks. <code>createEmptyChunk(chunkPos)</code> adds one (the chunk position is absolute). Setting a block close to the edge of an existing chunk adds the neighbours by itself. For anything further out, add its chunk first:</li>
</ul>
<pre><code>ChunkPos column = ChunkPos.containing(zonePos);
if (zone.chunkHolderAt(zone.relativeChunk(column)) == null) {
    zone.createEmptyChunk(column);
}</code></pre>
<ul>
<li>The first solid block's centre lands on the position you gave. After that the engine keeps the blocks where they are when the centre of mass moves.</li>
<li>Until its first tick a fresh pod reports stale world bounds. <code>refreshBounds()</code> then <code>catchUpLastBounds()</code> fixes that if something looks at <code>enclosingBox()</code> right away (SampCoasters does this).</li>
<li><strong>A pod needs weight!</strong> If its blocks weigh nothing in total (only blocks without a collision shape, like torches and flowers, or blocks set to mass 0), the engine breaks its blocks and removes it on the next tick.</li>
</ul>
<p><strong>Changing blocks later</strong></p>
<ul>
<li>Use the level with zone coordinates (<code>level.setBlock(zonePos, state, 3)</code>, <code>level.destroyBlock(zonePos, true)</code>) or the centered view. Weight, collision shape and buoyancy follow by themselves.</li>
<li>If breaking blocks cuts a pod into separate pieces, the pieces that break off become new pods with new UUIDs. The original keeps its UUID.</li>
<li>To hear about it, register a split observer once at start-up. It's told about each piece just before it breaks off, with the piece's blocks in the old pod's zone coordinates:</li>
</ul>
<pre><code>SplitDetector.addSplitObserver((level, bounds, blocks) -&gt; {
    // bounds is a box around the piece, blocks are its block positions
});</code></pre>

<h2>Removing a Pod</h2>
<pre><code>pod.homeZone().breakAllBlocks();  // only if the blocks should drop as items
pod.markForRemoval();             // the pod and its blocks are gone on the next tick</code></pre>
<ul>
<li><code>markForRemoval()</code> alone makes the blocks vanish without drops, block entity contents included. Entities living in the zone are put back into the world, except types in <code>#sampphysics:destroy_with_pod</code>.</li>
<li><code>serverGrid.removePod(pod, RemovalKind.REMOVED)</code> does the same at once. Don't pass <code>RemovalKind.UNLOADED</code>, that's for the engine's own parking.</li>
<li>The engine removes pods by itself when they weigh nothing, fall below y -10,000 or rise above y 100,000.</li>
</ul>

<h2>Reading How It Moves</h2>
<ul>
<li><code>pod.actualPose()</code>: <code>position()</code>, <code>attitude()</code>, <code>turningPoint()</code> as above. <code>pod.previousPose()</code> is where it was a tick earlier.</li>
<li><code>pod.enclosingBox()</code>: the box the pod covers in the world.</li>
<li><code>pod.homeZone().getBoundingBox()</code>: its blocks' box in zone coordinates, corners included (<code>minX()</code> ... <code>maxZ()</code>).</li>
<li><code>BodyControls.of(pod).getLinearVelocity(new Vector3d())</code> and <code>getAngularVelocity(new Vector3d())</code>: the solver's speeds, world axes, in blocks and radians per second.</li>
<li><code>Engine.TOOLKIT.velocityAt(level, zonePoint)</code>: how fast one point of a pod moves through the world.</li>
<li><code>pod.measuredVelocity</code> and <code>pod.measuredSpin</code>: how far the pose moved over the last tick, per second. The <code>vx</code> and <code>speed</code> selector options read these.</li>
<li><code>pod.massView()</code>: <code>kilograms()</code> (an ordinary block weighs 1), <code>centreOfMass()</code> (zone coordinates, null for a pod without weight), <code>inertiaMatrix()</code>, <code>isWeightless()</code>.</li>
<li>Weight comes from the blocks. Each block with a collision shape adds its <code>sampphysics:mass</code>.</li>
</ul>

<h2>Changing How It Moves</h2>
<p>All on <code>BodyControls</code>. Get one with <code>BodyControls.of(pod)</code>, which is null if the level has no physics.</p>
<table>
<thead><tr><th>Call</th><th>Point is in</th><th>Vector is in</th><th>What it does</th></tr></thead>
<tbody>
<tr><td><code>addSpeedAndSpin(speed, spin)</code></td><td></td><td>world axes</td><td>adds to the speed (blocks/s) and spin (radians/s)</td></tr>
<tr><td><code>addImpulseAt(at, impulse)</code></td><td>zone coordinates</td><td>the pod's own axes</td><td>a kick at a point (can make it spin)</td></tr>
<tr><td><code>addPushAndTwist(push, twist)</code></td><td></td><td>the pod's own axes</td><td>a kick at the centre plus a turning kick</td></tr>
<tr><td><code>addPush(push)</code>, <code>addTwist(twist)</code></td><td></td><td>the pod's own axes</td><td>one of the two</td></tr>
<tr><td><code>placeAt(to, facing)</code></td><td>world (where the centre of mass goes)</td><td>world turn</td><td>teleports it</td></tr>
</tbody>
</table>
<p>Impulses are mass times blocks per second. So with an ordinary block weighing 1, an impulse of 10 on a 10-block pod changes its speed by 1 block per second.</p>
<pre><code>BodyControls body = BodyControls.of(pod);
if (body != null) {
    body.addSpeedAndSpin(new Vector3d(0, 5, 0), new Vector3d());              // 5 blocks/s more upward

    BodyPose pose = pod.actualPose();
    Vector3d kick = pose.normalToLocal(new Vector3d(0, 0, -20));             // world north, in the pod's axes
    body.addImpulseAt(new Vector3d(pose.turningPoint()), kick);              // at the centre: no spin

    body.placeAt(new Vector3d(100, 80, 100), new Quaterniond());             // put it there, turned as it was built
}</code></pre>
<ul>
<li><code>PodPhysics.get(level).getPhysicsBackend()</code> (a <code>Backend</code>) has the lower-level versions that take the pod as first argument: <code>placeAt</code>, <code>addImpulse</code>, <code>addPushAndTwist</code> (with a wake flag), <code>addSpeedAndSpin</code>, <code>getLinearVelocity</code> and <code>getAngularVelocity</code>. It also has <code>rouse(pod)</code> to wake a resting pod and <code>cancelMotion(pod)</code> to stop it dead. SampCoasters mostly uses these.</li>
<li>A pod at rest falls asleep in the solver. The <code>BodyControls</code> calls wake it. Forces you queue (next section) only wake it when they change, so SampCoasters calls <code>rouse(pod)</code> after queuing forces to be sure.</li>
</ul>

<h2>Forces Every Substep</h2>
<p>The physics runs <strong>2 substeps per tick</strong> by default, each with its own <code>stepSeconds</code>. For a steady force (thrust, lift, hovering), queue it every substep:</p>
<pre><code>FabricBeforePhysicsStep.EVENT.register((physics, stepSeconds) -&gt; {
    ServerLevel level = physics.getLevel();
    for (SimulatedPod pod : PodGrid.forLevel(level).allPods()) {
        if (pod.isRemoved() || !"blimp".equals(pod.getName())) continue;
        Vector3dc centre = pod.massView().centreOfMass();
        if (centre == null) continue;
        // cancel gravity: the pod floats
        Vector3d up = SettingsByDimension.gravityAt(level).negate().mul(pod.massView().kilograms() * stepSeconds);
        pod.pendingForces(ForceKinds.UPLIFT.get()).addAndNote(centre, pod.actualPose().normalToLocal(up));
    }
});</code></pre>
<ul>
<li><code>pod.pendingForces(kind)</code> gives the queue for one kind of force. <code>addAndNote(at, impulse)</code> adds an impulse at a point, with <code>at</code> in zone coordinates and <code>impulse</code> in the pod's own axes. <code>forceSum().addPush(impulse)</code> and <code>forceSum().addTwist(turningImpulse)</code> add one without a point.</li>
<li>Queues are emptied at the start of every substep. Queue from <code>FabricBeforePhysicsStep</code> or from a block entity's <code>sampphysics$physicsStep</code> (see Block Entities). Anything queued at other times gets thrown away!</li>
<li>Amounts are impulses, so multiply the force you want by <code>stepSeconds</code>.</li>
<li>The kinds are <code>ForceKinds.THRUST</code>, <code>UPLIFT</code>, <code>DRAG_FORCE</code>, <code>BUOYANCY</code>, <code>BALLOONS</code>, <code>PULL</code> and <code>MAGNETISM</code> (call <code>.get()</code> on them). They all end up in the same sum, the kind is just a label.</li>
<li>Gravity is 11 blocks per second squared downward by default, not vanilla's numbers. <code>SettingsByDimension.gravityAt(level)</code> gives the vector of a level.</li>
</ul>

<h2>Joints</h2>
<p>Joints hold two pods together, or a pod to the world.</p>
<pre><code>Backend backend = PodPhysics.requireFor(pod.getLevel()).getPhysicsBackend();
BodyPose pose = pod.actualPose();

// pin a pod where it is (null is the world)
FixedJoint pin = backend.addJoint(null, pod, new FixedJointSetup(
        new Vector3d(pose.position()),       // world side: where its centre is now, world coordinates
        new Vector3d(pose.turningPoint()),   // pod side: its centre, zone coordinates
        new Quaterniond(pose.attitude())));  // keep its current turn

// later
if (pin != null &amp;&amp; pin.stillExists()) {
    pin.remove();
}</code></pre>
<ul>
<li><strong><code>addJoint(first, second, setup)</code></strong></li>
<ul>
<li><code>first</code> or <code>second</code> can be <code>null</code> for the world, but not both, and not the same pod twice.</li>
<li>It returns the joint, or null if it couldn't be made. It throws <code>IllegalArgumentException</code> if the setup doesn't pass its checks.</li>
<li><strong>Anchors:</strong> a pod's anchor is in that pod's zone coordinates, and the world's anchor is in world coordinates. Mixing them up is the check that fails! The engine re-bases anchors on the centre of mass every step, so they stay right when blocks change.</li>
</ul>
</ul>
<table>
<thead><tr><th>Setup</th><th>Joint you get</th><th>Holds</th></tr></thead>
<tbody>
<tr><td><code>FixedJointSetup(firstAttach, secondAttach, attitude)</code></td><td><code>FixedJoint</code></td><td>everything, it's a weld. <code>attitude</code> is how the second side is turned relative to the first. Welded pods don't collide with each other</td></tr>
<tr><td><code>HingeJointSetup(firstAttach, secondAttach, firstAxis, secondAxis)</code></td><td><code>HingeJoint</code></td><td>everything but turning around one axis. The axes are unit vectors in each side's own axes</td></tr>
<tr><td><code>FreeJointSetup(firstAttach, secondAttach, attitude)</code></td><td><code>FreeJoint</code></td><td>nothing by itself, use it with <code>driveAxis</code></td></tr>
<tr><td><code>CustomJointSetup(firstAttach, secondAttach, firstFrame, secondFrame, heldAxes)</code></td><td><code>CustomJoint</code></td><td>the <code>MotionAxis</code> values you list (<code>LINEAR_X</code> ... <code>ANGULAR_Z</code>), measured in the two frames. Leave <code>heldAxes</code> out to start with none</td></tr>
</tbody>
</table>
<pre><code>// a ball joint: the two points stay together, turning is free
CustomJoint ball = backend.addJoint(ship, buoy, new CustomJointSetup(
        shipSpot, buoySpot, new Quaterniond(), new Quaterniond(),
        EnumSet.of(MotionAxis.LINEAR_X, MotionAxis.LINEAR_Y, MotionAxis.LINEAR_Z)));

// a door that swings to 90 degrees and stays there (tune the spring and damping)
HingeJoint hinge = backend.addJoint(ship, door, new HingeJointSetup(
        shipSpot, doorSpot, new Vector3d(0, 1, 0), new Vector3d(0, 1, 0)));
if (hinge != null) {
    hinge.driveAxis(HingeJoint.SERVO_AXIS, Math.toRadians(90), 500.0, 50.0, false, 0.0);
}</code></pre>
<ul>
<li><strong>Every joint has:</strong></li>
<ul>
<li><code>remove()</code> and <code>stillExists()</code>.</li>
<li><code>allowContacts(boolean)</code>: whether the two sides collide with each other.</li>
<li><code>readImpulses(linear, angular)</code>: how hard the joint pulled in the last step.</li>
<li><code>driveAxis(axis, goal, spring, damping, limited, limit)</code>: a spring on one axis pulling towards <code>goal</code> (blocks, or radians on turning axes). With <code>limited</code> true, <code>limit</code> caps its force. <code>HingeJoint.SERVO_AXIS</code> is a hinge's turning axis.</li>
</ul>
<li><code>CustomJoint</code> also has <code>moveFirstFrame(anchor, frame)</code>, <code>moveSecondFrame(anchor, frame)</code>, <code>limitAxis(axis, lowest, highest)</code> and <code>holdAxes(axes...)</code>.</li>
<li><strong>Joints are not saved!</strong> They also disappear when either pod unloads or is removed (<code>stillExists()</code> turns false). Keep what you need to rebuild them (pod UUIDs, anchors) and add them again once both pods are loaded. SampCoasters checks its joints every tick and re-adds missing ones.</li>
</ul>

<h2>Blocks That Do Things</h2>
<p>These are interfaces in <code>dev.samp.sampphysics.engine.blocks</code>. Put them on your <code>Block</code> or <code>BlockEntity</code> class. Lifting and gyro blocks are picked up when the block is placed in a zone or loaded with one. The shape, weight and hit ones are read whenever the physics looks at the block.</p>
<ul>
<li><strong><code>LiftingBlock</code></strong> (block): wings, sails, fins.</li>
<ul>
<li><code>sampphysics$liftNormal(BlockState)</code> returns the <code>Direction</code> the surface faces.</li>
<li>Optional: <code>sampphysics$liftFactor()</code> (default 0.475), <code>sampphysics$faceDrag()</code> (0.75) and <code>sampphysics$plainDrag()</code> (about 0.069).</li>
<li>Every substep the engine works out lift and drag from how the air flows past the block, scaled by the air pressure at its height.</li>
</ul>
</ul>
<pre><code>public class SailBlock extends Block implements LiftingBlock {
    public SailBlock(Properties properties) {
        super(properties);
    }

    @Override
    public Direction sampphysics$liftNormal(BlockState state) {
        return Direction.UP;
    }
}</code></pre>
<ul>
<li><strong><code>GyroBlockEntity</code></strong> (block entity): a spinning wheel. <code>sampphysics$wheelSpin(Vector3d into)</code> writes the wheel's spin in the pod's axes. When it changes, the pod gets a matching twist, weighted by the block's mass and its <code>sampphysics:inertia</code>.</li>
<li><strong><code>CustomPodShape</code></strong> (block): <code>shapeOnPod(BlockGetter, BlockState)</code> returns the shape the physics uses for this block instead of its normal collision shape. Another way is to check in <code>getCollisionShape</code> whether the context is a <code>ColliderContext</code>. <code>ColliderContext.get()</code> is the one the physics asks with.</li>
<li><strong><code>CustomMassCentre</code></strong> (block): <code>centreOfMass(BlockGetter, BlockState)</code> returns where the weight sits inside the block (0 to 1 on each axis).</li>
<li><strong><code>HitReactingBlock</code></strong> (block): <code>sampphysics$hitReaction()</code> returns a <code>HitReaction</code>. Its <code>sampphysics$react(struck, otherStruck, where, speed)</code> runs when the block is hit during a physics step and returns a <code>HitReaction.HitOutcome(slideMotion, dropContact)</code>, or <code>HitOutcome.NONE</code>. It runs inside the step, and <code>PodPhysics.requireStepping().getLevel()</code> gives you the level there. The bell, beehive, TNT and fragile blocks are done this way.</li>
<li><strong><code>BlockMoveListener</code></strong> (block): <code>aboutToMove(from, to, state, fromPos, toPos)</code> and <code>justMoved(...)</code> run around <code>PodAssembler</code> moving the block into a zone. The block entity data is already copied when <code>justMoved</code> runs.</li>
</ul>
<p>The physics works out a block's shape, friction, bounce, volume and hit reaction <strong>once per block state per world</strong>, from the block on its own (no neighbours, no block entity). Make them depend on the block state and nothing else!</p>

<h2>Block Entities on Pods</h2>
<p>Block entities on a pod tick like anywhere else. To take part in the physics, implement <code>ActingBlockEntity</code>:</p>
<pre><code>public class ThrusterBlockEntity extends BlockEntity implements ActingBlockEntity {

    @Override
    public void sampphysics$physicsStep(SimulatedPod on, BodyControls body, double stepSeconds) {
        BlockPos at = this.getBlockPos();                           // zone coordinates
        Vector3d spot = new Vector3d(at.getX() + 0.5, at.getY() + 0.5, at.getZ() + 0.5);
        Vector3d push = new Vector3d(0, 0, -40.0 * stepSeconds);    // towards the pod's own north
        on.pendingForces(ForceKinds.THRUST.get()).addAndNote(spot, push);
    }
}</code></pre>
<ul>
<li><code>sampphysics$tickOnPod(SimulatedPod on)</code>: once per server tick, before that tick's physics.</li>
<li><code>sampphysics$physicsStep(SimulatedPod on, BodyControls body, double stepSeconds)</code>: every substep, before the built-in lift, drag and buoyancy.</li>
<li><code>sampphysics$loadTogether()</code> (defaults to <code>sampphysics$linkedPods()</code>): pods that have to be parked and loaded together with this one, like a coupled train, so a group never comes back half. Null means none.</li>
<li>Server only. The client never calls these.</li>
<li>From inside any block entity, <code>Engine.TOOLKIT.ownerOf(this)</code> gives its pod (null when it isn't on one).</li>
</ul>

<h2>Entities and Pods</h2>
<ul>
<li><strong>Standing on or riding on it.</strong></li>
<ul>
<li>The entity lives in the world and is carried along. <code>Engine.TOOLKIT.carryingPod(entity)</code>, <code>lastCarryingPod(entity)</code>, <code>carryingOrVehiclePod(entity)</code> and <code>podOfVehicle(entity)</code> tell you which pod.</li>
</ul>
<li><strong>Living in its zone.</strong></li>
<ul>
<li>Seats, item frames, paintings and the other types in <code>#sampphysics:retain_in_pod</code> sit at zone coordinates and are drawn where the pod is. <code>Engine.TOOLKIT.ownerOf(entity)</code> gives their pod.</li>
</ul>
<li>Any other entity added inside a zone (an item dropped by a block on a pod, a mob you spawn at a zone position) gets moved out to the matching spot in the world straight away. So spawning at a zone position is fine!</li>
<li><code>#sampphysics:destroy_with_pod</code> entities are removed when their pod is deleted. <code>#sampphysics:destroy_when_leaving_zone</code> entities (minecarts, armor stands) are removed when they leave their pod's blocks.</li>
</ul>

<h2>Raycasts</h2>
<p><code>level.clip(...)</code> hits pods as well as the world. A hit on a pod comes back in zone coordinates. A few extras are on <code>ClipContextExtra</code>, just cast the <code>ClipContext</code> to it:</p>
<pre><code>ClipContext ray = new ClipContext(from, to, ClipContext.Block.COLLIDER, ClipContext.Fluid.NONE, CollisionContext.empty());
((ClipContextExtra) ray).sampphysics$setPodToSkip(myPod);   // ignore one pod
BlockHitResult hit = level.clip(ray);
Vec3 inWorld = Engine.TOOLKIT.toWorldSpace(level, hit.getLocation());</code></pre>
<ul>
<li><code>sampphysics$setPodSkipTest(pod -&gt; ...)</code>: ignore every pod the test says yes to.</li>
<li><code>sampphysics$setSkipsWorld(true)</code>: hit pods only.</li>
<li><code>sampphysics$setStaysLocal(true)</code>: a plain vanilla raycast that ignores pods.</li>
</ul>

<h2>Events</h2>
<p>They live in <code>dev.samp.sampphysics.engine.loader.fabric.callbacks</code>. Register them in <code>onInitialize</code>.</p>
<table>
<thead><tr><th>Event</th><th>Called with</th><th>When</th></tr></thead>
<tbody>
<tr><td><code>FabricPodsReady.EVENT</code></td><td><code>(level, grid)</code></td><td>a level's grid was made: server levels while the world loads, client levels the first time they're used after joining or changing dimension</td></tr>
<tr><td><code>FabricBeforePhysicsStep.EVENT</code></td><td><code>(physics, stepSeconds)</code></td><td>every substep, after block entities and the built-in lift, drag, buoyancy and gyros, right before queued forces go in</td></tr>
<tr><td><code>FabricAfterPhysicsStep.EVENT</code></td><td><code>(physics, stepSeconds)</code></td><td>every substep, after the solver ran and the poses were read back</td></tr>
</tbody>
</table>
<p>To hear about pods coming and going, add a <code>PodListener</code> to a grid. <code>FabricPodsReady</code> is the place for it:</p>
<pre><code>FabricPodsReady.EVENT.register((level, grid) -&gt; {
    if (grid instanceof ServerPodGrid serverGrid) {
        serverGrid.addPodListener(new PodListener() {
            @Override
            public void podRemoved(Pod gone, RemovalKind why) {
                if (why == RemovalKind.REMOVED) {
                    // deleted for good, not just unloaded
                }
            }
        });
    }
});</code></pre>
<ul>
<li><code>afterPodAdded(pod)</code> runs the moment a pod is registered. When it's being assembled, loaded from disk or split off, its blocks, name and extra data <strong>are not there yet</strong>. Look at them on the next tick!</li>
<li><code>podRemoved(pod, why)</code> runs before the blocks go, so you can still read them. <code>RemovalKind.REMOVED</code> means deleted for good. <code>RemovalKind.UNLOADED</code> means parked or the world is closing, and it will come back.</li>
<li><code>tick(grid)</code> runs once per tick, after that tick's physics.</li>
<li>A listener on a <code>ClientPodGrid</code> hears about <code>DrawnPod</code>s arriving and leaving on the client. There, a pod that just went out of range is reported as <code>REMOVED</code> too.</li>
</ul>

<h2>The Client Side</h2>
<ul>
<li><strong>What SampPhysics does on the client:</strong></li>
<ul>
<li>Keeps a <code>DrawnPod</code> for every pod near you, in <code>ClientPodGrid</code>, and smooths its movement between server updates (it shows the pod a couple of ticks behind the server).</li>
<li>Keeps the pod's zone chunks, so <code>level.getBlockState(zonePos)</code> works on the client.</li>
<li>Draws entities that stand on a pod or live in its zone at the right place, with their shadows.</li>
<li>Makes the crosshair, breaking, placing and using items work on pods.</li>
<li>Plays sounds and shows particles from pod blocks where the pod is.</li>
</ul>
<li><strong>What it doesn't do in 0.1.0: draw the pod's blocks and block entities!</strong></li>
<ul>
<li>Your mod draws its pods. SampCoasters draws its carts, balloons and rivets itself, the same way.</li>
</ul>
</ul>
<pre><code>// client-only code, called from your renderer
ClientLevel level = Minecraft.getInstance().level;
ClientPodGrid pods = level == null ? null : PodGrid.forLevel(level);
if (pods != null) {
    for (DrawnPod pod : pods.allPods()) {
        if (!pod.isFullyReceived()) continue;                        // its blocks haven't all arrived yet
        Matrix4d zoneToWorld = pod.shownPose(partialTick).toMatrix(new Matrix4d());
        Box3ic box = pod.homeZone().getBoundingBox();
        for (BlockPos p : BlockPos.betweenClosed(box.minX(), box.minY(), box.minZ(), box.maxX(), box.maxY(), box.maxZ())) {
            BlockState state = level.getBlockState(p);
            // draw state at p, moved by zoneToWorld (and by minus the camera position, as usual)
        }
    }
}</code></pre>
<p><code>pod.shownPose()</code> without an argument uses the current frame's partial tick.</p>

<h2>Saving</h2>
<p>It's automatic! Pods are saved with the world into <code>&lt;world&gt;/sampphysics/pods</code>. Please don't read, write or move those files yourself. The first time an older world is opened, its physics data is copied to <code>&lt;world&gt;/sampphysics/backups</code> before anything changes.</p>
<ul>
<li><strong>What's saved:</strong> blocks, block entities (with their own data as usual), biome, lighting, pose, speed, name and extra data. Joints are not.</li>
<li><strong>Your own data on a pod</strong></li>
<ul>
<li>Block entities on the pod save as normal.</li>
<li><code>pod.setModData(tag)</code> and <code>pod.getModData()</code> hold one NBT compound per pod (null until set). It's saved with the pod, can be edited with <code>/sampphysics data</code> and isn't sent to players. Several mods share it, so keep yours under your mod id as a key.</li>
</ul>
<li><strong>Don't keep <code>SimulatedPod</code> objects!</strong></li>
<ul>
<li>When the chunks under a pod unload, it's saved and taken out (parked). When they load again, a new <code>SimulatedPod</code> object is made.</li>
<li>Keep <code>lastingId()</code> and look it up with <code>grid.owningPod(id)</code>. <code>isRemoved()</code> tells you an old object is dead.</li>
<li>A pod that moves into unloaded chunks is parked there too, unless a player is on board. Then the engine keeps those chunks loaded.</li>
</ul>
<li><strong>Store positions on a pod relative to <code>zone.middleBlock()</code></strong> (the <code>centeredAccess()</code> coordinates), not as raw zone coordinates.</li>
<ul>
<li>If a saved pod's zone is taken when it loads, it moves to a free zone and every raw zone coordinate changes. Positions relative to the middle stay the same. SampCoasters stores pod UUID plus middle-relative cell.</li>
</ul>
</ul>

<h2>Multiplayer</h2>
<ul>
<li>Pods are sent to players within 320 blocks. The pod's name goes along, its extra data doesn't.</li>
<li><code>pod.getWatchingPlayers()</code> lists the UUIDs of the players that get its updates. <code>pod.watcherSink().deliver(...)</code> sends your own custom payloads to exactly those players (register the payload with Fabric as usual).</li>
<li>Everything goes over the normal game connection.</li>
</ul>

<h2>Threads, Ticks and Substeps</h2>
<ul>
<li>Everything runs on the server thread: grids, <code>SimulatedPod</code>s, the physics and its events. <code>DrawnPod</code>s live on the client thread. None of it is made for other threads.</li>
<li>Each level steps its pods at the start of its own tick, and not while the game is frozen with <code>/tick freeze</code>.</li>
<li><strong>One server tick, in order:</strong></li>
<ul>
<li>Each pod ticks, and removed pods are dropped.</li>
<li><code>ActingBlockEntity.sampphysics$tickOnPod</code> for every acting block entity.</li>
<li>Each substep (2 by default): <code>sampphysics$physicsStep</code>, built-in lift, drag, buoyancy and gyros, <code>FabricBeforePhysicsStep</code>, queued forces, the solver, poses read back, <code>FabricAfterPhysicsStep</code>.</li>
<li>Poses go out to players, then <code>PodListener.tick</code>.</li>
</ul>
<li>Always use the <code>stepSeconds</code> you're given instead of assuming a step length.</li>
<li>Code that runs every substep runs 40 times a second per level, so keep it light!</li>
</ul>

<h2>What's Safe to Build On</h2>
<ul>
<li><strong>Meant for mods</strong> (names can still change before 1.0):</li>
<ul>
<li><code>Engine.TOOLKIT</code> and the <code>EngineToolkit</code> methods in this guide.</li>
<li><code>PodGrid</code>, <code>ServerPodGrid</code>, <code>ClientPodGrid</code>, <code>PodListener</code>, <code>RemovalKind</code>.</li>
<li><code>Pod</code>, <code>SimulatedPod</code>, <code>DrawnPod</code>, <code>Zone</code>, <code>ServerZone</code>, <code>ClientZone</code>, <code>CenteredZoneAccess</code>.</li>
<li><code>BodyPose</code>, <code>BodyPosec</code>, <code>Box3d</code>, <code>Box3i</code> and their read-only views.</li>
<li><code>PodAssembler.assemblePod</code> and <code>findConnectedBlocks</code>.</li>
<li><code>PodPhysics.get</code>, <code>requireFor</code>, <code>getPhysicsBackend</code>, <code>bodyOf</code>, <code>BodyControls</code>, and the joint, motion and waking calls of <code>Backend</code>.</li>
<li>Everything in <code>simulation.joints</code>, <code>ForceKinds</code>, <code>ForceQueue</code>, <code>ForceSum</code>.</li>
<li>The interfaces in <code>engine.blocks</code>, <code>ColliderContext</code>, <code>HitReaction</code>, <code>ClipContextExtra</code>.</li>
<li>The three Fabric events, <code>SplitDetector.addSplitObserver</code>, <code>SettingsByDimension.gravityAt</code> and <code>airPressureAt</code>, <code>BlockProperties</code>.</li>
<li><code>PodArgument</code> for your own commands.</li>
</ul>
<li><strong>Not for mods:</strong></li>
<ul>
<li><code>hooks</code> (the mixins), <code>access</code> (except <code>ClipContextExtra</code>), <code>loader.services</code>, <code>net</code>, <code>pod.save</code> (except <code>RemovalKind</code>), <code>pod.tick.chunks</code>, <code>simulation.backend</code>, <code>shim</code>, <code>tools</code>, <code>helpers</code>, <code>compat</code>, and <code>dev.samp.sampphysics.bridge</code> and <code>dev.samp.sampphysics.save</code>.</li>
<li><code>loader.forge.callbacks</code>. SampPhysics never fires those events on Fabric, so use the <code>loader.fabric.callbacks</code> ones.</li>
<li>Anything marked <code>@ApiStatus.Internal</code> or <code>@Deprecated</code>.</li>
<li>Writing to public static fields such as <code>PodGrid.DEFAULT_SIDE_BITS</code>, <code>PodGrid.DEFAULT_ZONE_BITS</code>, <code>PodPhysics.STEPPING</code>, <code>FloaterMaterials.materialsById</code>, or the settings in <code>EngineOptions</code>, <code>ServerOptions</code> and <code>ClientOptions</code>.</li>
<li>The packages <code>dev.samp.sampphysics.api</code>, <code>internal</code> and <code>client</code>.</li>
</ul>
</ul>

<h2>Your Own Commands</h2>
<p>SampPhysics' own <code>/sampphysics</code> command uses the argument type <code>sampphysics:pod</code>, and so can your commands. This one names a pod, so <code>name=</code> selectors can find it:</p>
<pre><code>CommandRegistrationCallback.EVENT.register((dispatcher, context, selection) -&gt; dispatcher.register(
        Commands.literal("podname").requires(Commands.hasPermission(Commands.LEVEL_GAMEMASTERS))
                .then(Commands.argument("pod", PodArgument.onePod())
                        .then(Commands.argument("name", StringArgumentType.word())
                                .executes(c -&gt; {
                                    SimulatedPod pod = PodArgument.onePodFrom(c, "pod");
                                    pod.changeName(StringArgumentType.getString(c, "name"));
                                    return 1;
                                })))));</code></pre>
<p><code>PodArgument.everyPod()</code> with <code>PodArgument.podsFrom(context, name)</code> takes several. The commands page lists the selectors and options players can type.</p>

<h2>Worked Example: A Rocket!</h2>
<p>Sneak and right-click your build with a blaze rod. It becomes a pod, gets a push upward, and keeps climbing on its own thrust until it's above y 250.</p>
<pre><code>package com.example.rocket;

import dev.samp.sampphysics.engine.loader.fabric.FabricEntry;
import dev.samp.sampphysics.engine.loader.fabric.callbacks.FabricBeforePhysicsStep;
import dev.samp.sampphysics.engine.pod.SimulatedPod;
import dev.samp.sampphysics.engine.pod.build.PodAssembler;
import dev.samp.sampphysics.engine.pod.grid.PodGrid;
import dev.samp.sampphysics.engine.pod.grid.ServerPodGrid;
import dev.samp.sampphysics.engine.simulation.bodies.BodyControls;
import dev.samp.sampphysics.engine.simulation.forces.ForceKinds;
import net.fabricmc.api.ModInitializer;
import net.fabricmc.fabric.api.event.player.UseBlockCallback;
import net.minecraft.network.chat.Component;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.tags.BlockTags;
import net.minecraft.world.InteractionResult;
import net.minecraft.world.item.Items;
import org.joml.Vector3d;
import org.joml.Vector3dc;

public final class RocketMod implements ModInitializer {
    private static final int MOST_BLOCKS = 4096;

    @Override
    public void onInitialize() {
        FabricEntry.ensureStarted();

        UseBlockCallback.EVENT.register((player, level, hand, hit) -&gt; {
            if (!player.isShiftKeyDown() || !player.getItemInHand(hand).is(Items.BLAZE_ROD)) {
                return InteractionResult.PASS;
            }
            if (!(level instanceof ServerLevel serverLevel)) {
                return InteractionResult.SUCCESS;
            }

            PodAssembler.ConnectedBlocks found = PodAssembler.findConnectedBlocks(hit.getBlockPos(), serverLevel, MOST_BLOCKS,
                    (from, fromState, to, toState, side) -&gt; !toState.is(BlockTags.DIRT) &amp;&amp; !toState.is(BlockTags.BASE_STONE_OVERWORLD));
            if (found.verdict() != PodAssembler.ConnectedBlocks.State.SUCCESS) {
                player.sendSystemMessage(Component.translatable(found.verdict().messageKey, MOST_BLOCKS));
                return InteractionResult.FAIL;
            }

            SimulatedPod rocket = PodAssembler.assemblePod(serverLevel, hit.getBlockPos(), found.blocks(), found.enclosingBox());
            rocket.changeName("rocket");
            BodyControls body = BodyControls.of(rocket);
            if (body != null) {
                body.addSpeedAndSpin(new Vector3d(0, 6, 0), new Vector3d());
            }
            return InteractionResult.SUCCESS;
        });

        FabricBeforePhysicsStep.EVENT.register((physics, stepSeconds) -&gt; {
            ServerPodGrid pods = PodGrid.forLevel(physics.getLevel());
            for (SimulatedPod pod : pods.allPods()) {
                if (pod.isRemoved() || !"rocket".equals(pod.getName()) || pod.actualPose().position().y() &gt; 250) {
                    continue;
                }
                Vector3dc centre = pod.massView().centreOfMass();
                if (centre == null) {
                    continue;
                }
                Vector3d thrust = new Vector3d(0, pod.massView().kilograms() * 12.0 * stepSeconds, 0);
                pod.pendingForces(ForceKinds.THRUST.get()).addAndNote(centre, thrust);
            }
        });
    }
}</code></pre>
<ul>
<li><strong>What to notice!</strong></li>
<ul>
<li>The connection test skips dirt and base stone, so the rocket takes everything touching the clicked block but not the ground it stands on.</li>
<li>The click arrives on both sides. The client answers <code>SUCCESS</code> so the hand swings and the server gets the click, and only the server touches pods.</li>
<li>The thrust is 12 blocks per second squared along the rocket's own up axis. Gravity is 11, so it climbs slowly, and if it tips over it flies off sideways like a real one!</li>
<li>The name is saved, so the rocket keeps flying after a reload.</li>
<li>Because SampPhysics doesn't draw pod blocks yet (see The Client Side), you'll see anyone standing on the rocket fly off with it, but not the rocket's blocks until your mod draws them.</li>
</ul>
<li>To run it, add <code>"sampphysics": "&gt;=0.1.0"</code> to <code>depends</code>, register <code>com.example.rocket.RocketMod</code> as a <code>main</code> entrypoint, and put the SampPhysics jar on your build path as shown in Setting Up.</li>
</ul>

<p style="text-align: center;"><em>Please report any bugs on GitHub, thank you! :D</em></p>