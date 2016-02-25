== Client Move Packet (`CLC_MOVE` (0x02))

=== Purpose

Sent each frame (each time the client's screen is redrawn), this message indicates to
the server how the player is moving.  Each message contains not only how the client
is moving currently, but how the client was moving for the last two frames.  Along
with how much time passes between frames (which is also included), this gives the server
three data points with which to work. Therefore, it can do prediction based not only on
velocity, but on acceleration.

The please note the section that is repeated 3 times (once for the current move, once
for the previous move, and once for the move before that).

Sent each frame (each time the client's screen is redrawn), this message indicates to
the server how the player is moving.  Each message contains not only how the client
is moving currently, but how the client was moving for the last two frames.  Along
with how much time passes between frames (which is also included), this gives the server
three data points with which to work. Therefore, it can do prediction based not only on
velocity, but on acceleration.

The please note the section that is repeated 3 times (once for the current move, once
for the previous move, and once for the move before that).

=== Data

<table border="1" width="100%" cellspacing="0" cellpadding="5">
  <tr>
    <th nowrap valign="top">Field</th>
    <th nowrap valign="top">Length</th>
    <th nowrap valign="top">Notes</th>
  </tr>
  <tr>
    <td nowrap valign="top">CheckSum</td>
    <td nowrap valign="top">Byte</td>
    <td valign="top">The checksum is calculated based on the contents of the rest of the move
    message.  [[This page|MoveChecksum]] discusses the checksum in greater detail.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Frame Number</td>
    <td nowrap valign="top">Long (4 bytes)</td>
    <td valign="top">This is value of the frame that the client last received from the server
    via a <a href="svc_frame.asp">SVC_FRAME</a> message.</td>
  </tr>
  <tr>
    <td nowrap valign="top" colspan="3">The following is the set of fields
    that is included **3** times.
    </td>
  </tr>
  <tr>
    <td nowrap valign="top">BitMask</td>
    <td nowrap valign="top">Byte</td>
    <td valign="top">This bitmask indicates what fields are included.  The next 8 fields
    are checked against this byte, and if their bit is set then that field is included in this
    message.  If it is not set, then it is not included.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Orientation (Pitch)</td>
    <td nowrap valign="top">Short (2 bytes)</td>
    <td valign="top">This is the pitch angle of the client.  It indicates how much the
    client is looking up or down.  Please keep in mind that the axes are <strong>reversed</strong>.
      A positive pitch indicates the player is looking down, and a negative pitch
    indicates the player is looking up (like flying an airplane).  A zero value indicates
    the client is looking straight ahead.  Conversions between angles and shorts can be
    done with [[this code|HelperCode]].  This field is present if
    bit 0x01 is set in the bitmask.<br>
    **NOTE**: Be sure to subtract the pitch value from the DeltaAngles field sent
    in a <a href="svc_playerinfo.asp">SVC_PLAYERINFO</a> message.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Orientation (Yaw)</td>
    <td nowrap valign="top">Short (2 bytes)</td>
    <td valign="top">This is the yaw angle of the client.  It indicates what direction
    the client is facing in the X/Y plane.  <a href="#AxisRelations">This table</a>
    explains how yaw angle relates to then direction the client is facing.  Conversions
    between angles and shorts can be done with <a href="code.asp#AnglesShorts">this code</a>.
    This field is present if bit 0x02 is set in the bitmask.<br>
    <strong>NOTE</strong>: Be sure to subtract the yaw value from the DeltaAngles field sent
    in a <a href="svc_playerinfo.asp">SVC_PLAYERINFO</a> message.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Orientation (Roll)</td>
    <td nowrap valign="top">Short (2 bytes)</td>
    <td valign="top">This is the roll angle of the client.  It is not used in most Quake
    games (ever see a player turn cartwheels!?), and is included only for completeness /
    future use.  Conversions between angles and shorts can be done with <a href="code.asp#AnglesShorts">this code</a>.  This field is present if bit 0x04 is set
    in the bitmask.<br>
    <strong>NOTE</strong>: Be sure to subtract the roll value from the DeltaAngles field sent
    in a <a href="svc_playerinfo.asp">SVC_PLAYERINFO</a> message.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Velocity (Forward)</td>
    <td nowrap valign="top">Short (2 bytes)</td>
    <td valign="top">This is the speed the client is moving forward (or backward, if
    negative).  The actual direction you move in relation to the X/Y coordinates on the
    map depends on the <strong>yaw angle</strong>.  This field is present if bit 0x08 is
    set in the bitmask.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Velocity (Right)</td>
    <td nowrap valign="top">Short (2 bytes)</td>
    <td valign="top">This is the speed the client is moving (strafing) to the right (or left,
    if negative).  The actual direction you move in relation to the X/Y coordinates on
    the map depends on the <strong>yaw angle</strong>.  However, <strong>right</strong>
    is always 90° to the right of whatever direction <strong>forward</strong> is.  This
    field is present if bit 0x10 is set in the bitmask.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Velocity (Up)</td>
    <td nowrap valign="top">Short (2 bytes)</td>
    <td valign="top">This is the speed the client is moving (usually swimming, or sometimes
    flying) up (or down, if negative).  It will also indicate a &quot;jump&quot; when
    positive, or a &quot;crouch&quot; when negative.  This field is present if bit 0x20
    is set in the bitmask.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Buttons</td>
    <td nowrap valign="top">Byte</td>
    <td valign="top">This is a bitmask that indicates what other actions the client is
    performing.  The bitmask fields are <a href="#Button">listed below</a>.  This
    field is present if bit 0x40 is set in the bitmask.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Impulse</td>
    <td nowrap valign="top">Byte</td>
    <td valign="top">This indicates what &quot;impulse&quot; command the client has issued for
    special server functions.  This field is present if bit 0x80 is set in the bitmask.
      In the original Quake, the impulse value was used for weapon selection.  
    However, this has been abandoned in favor of the &quot;use &lt;weapon name&gt;&quot;
    command, which is sent as <a href="clc_stringcmd.asp">CLC_STRINGCMD</a> message.</td>
  </tr>
  <tr>
    <td nowrap valign="top">Milliseconds</td>
    <td nowrap valign="top">Byte</td>
    <td valign="top">This is the amount of time (in milliseconds) between this move command,
    and the previous (remember, there are three in a single move message).  It is
    approximately the time it takes the client to render one complete frame.  If you know
    the frames per second (FPS) of your client, this value should approximately be equal to
    (1000 / FPS).</td>
  </tr>
  <tr>
    <td nowrap valign="top">Lighting</td>
    <td nowrap valign="top">Byte</td>
    <td valign="top">This is the amount of light directly under the client's player model as
    rendered by the client.  There are 256 possible values (0x00 is complete darkness,
    0xFF is bright light).</td>
  </tr>
  <tr>
    <td nowrap valign="top" colspan="3">End set of repeated fields</td>
  </tr>
</table>

==== <a name="AxisRelations">Axis Relation to Yaw Angles</a>

<em>Indicates how the player's coordinates change when &quot;Forward&quot; and
&quot;Right&quot; are positive.</em>

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th valign="top" align="center">Yaw Angle</th>
    <th valign="top" align="center">&quot;Forward&quot;</th>
    <th valign="top" align="center">&quot;Right&quot;</th>
  </tr>
  <tr>
    <td valign="top" align="center"><p align="center">0º</td>
    <td valign="top" align="center"><p align="center">X+</td>
    <td valign="top" align="center">Y-</td>
  </tr>
  <tr>
    <td valign="top" align="center">90º</td>
    <td valign="top" align="center">Y+</td>
    <td valign="top" align="center">X+</td>
  </tr>
  <tr>
    <td valign="top" align="center">180º</td>
    <td valign="top" align="center">X-</td>
    <td valign="top" align="center">Y+</td>
  </tr>
  <tr>
    <td valign="top" align="center">-90º</td>
    <td valign="top" align="center">Y-</td>
    <td valign="top" align="center">X-</td>
  </tr>
</table>

==== <a name="Button">Possible Button Values</a>

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th valign="top" align="left">Value</th>
    <th valign="top" align="left">Name</th>
    <th valign="top" align="left">Description</th>
  </tr>
  <tr>
    <td valign="top" align="left">0x01</td>
    <td valign="top" align="left">BUTTON_ATTACK</td>
    <td valign="top" align="left">Indicates &quot;+attack&quot;</td>
  </tr>
  <tr>
    <td valign="top" align="left">0x02</td>
    <td valign="top" align="left">BUTTON_USE</td>
    <td valign="top" align="left">Indicates &quot;+use&quot;</td>
  </tr>
  <tr>
    <td valign="top" align="left">0x80</td>
    <td valign="top" align="left">BUTTON_ANY</td>
    <td valign="top" align="left">Indicates that at least one key is pressed<br>
    Used to proceed to the next level during intermission</td>
  </tr>
</table>
