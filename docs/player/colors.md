# Player Colors

Each person able to interact with objects in-game is assigned a Player Color to represent them. This is chosen when a Player picks a seat color or is assigned one by the host. Many functions refer to these Players or their hand zones, and it does so via color names. All color names are strings and are case sensitive within functions.

Games support up to 16 players. Navy, Pine, Mint, Tan, Sky and Plum have no hand zones on existing tables unless a mod adds them. Grey remains the spectator color and Black the Game Master color.

Each color also has an RGB value associated with it. For more information on the RGB Color standard, view the [Color section](../types.md#color).

<table class="playerColorTable">
	<thead>
		<tr>
			<th>Color Name</th>
			<th>Color Swatch</th>
			<th>RGB</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>White</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #FFFFFF; display: block; margin: auto;"></div></td>
			<td>{1, 1, 1}</td>
		</tr>
		<tr>
			<td>Brown</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #713b17; display: block; margin: auto;"></div></td>
			<td>{0.443, 0.231, 0.09}</td>
		</tr>
		<tr>
			<td>Red</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #da1918; display: block; margin: auto;"></div></td>
			<td>{0.856, 0.1, 0.094}</td>
		</tr>
		<tr>
			<td>Orange</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #f4641d; display: block; margin: auto;"></div></td>
			<td>{0.956, 0.392, 0.113}</td>
		</tr>
		<tr>
			<td>Yellow</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #e7e52c; display: block; margin: auto;"></div></td>
			<td>{0.905, 0.898, 0.172}</td>
		</tr>
		<tr>
			<td>Green</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #31b32b; display: block; margin: auto;"></div></td>
			<td>{0.192, 0.701, 0.168}</td>
		</tr>
		<tr>
			<td>Teal</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #21b19b; display: block; margin: auto;"></div></td>
			<td>{0.129, 0.694, 0.607}</td>
		</tr>
		<tr>
			<td>Blue</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #1f87ff; display: block; margin: auto;"></div></td>
			<td>{0.118, 0.53, 1}</td>
		</tr>
		<tr>
			<td>Purple</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #a020f0; display: block; margin: auto;"></div></td>
			<td>{0.627, 0.125, 0.941}</td>
		</tr>
		<tr>
			<td>Pink</td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #f570ce; display: block; margin: auto;"></div></td>
			<td>{0.96, 0.439, 0.807}</td>
		</tr>
		<tr>
			<td>Navy</td>
			<td><div style="height: 100px; width: 100px; background-color: #1F3A8B;"></div></td>
			<td>{31 / 255, 58 / 255, 139 / 255}</td>
		</tr>
		<tr>
			<td>Pine</td>
			<td><div style="height: 100px; width: 100px; background-color: #036F4F;"></div></td>
			<td>{3 / 255, 111 / 255, 79 / 255}</td>
		</tr>
		<tr>
			<td>Mint</td>
			<td><div style="height: 100px; width: 100px; background-color: #B4FDC0;"></div></td>
			<td>{180 / 255, 253 / 255, 192 / 255}</td>
		</tr>
		<tr>
			<td>Tan</td>
			<td><div style="height: 100px; width: 100px; background-color: #CDAB80;"></div></td>
			<td>{205 / 255, 171 / 255, 128 / 255}</td>
		</tr>
		<tr>
			<td>Sky</td>
			<td><div style="height: 100px; width: 100px; background-color: #4BD2FF;"></div></td>
			<td>{75 / 255, 210 / 255, 255 / 255}</td>
		</tr>
		<tr>
			<td>Plum</td>
			<td><div style="height: 100px; width: 100px; background-color: #995380;"></div></td>
			<td>{153 / 255, 83 / 255, 128 / 255}</td>
		</tr>
		<tr>
			<td>Grey<br><i>(spectator)</i></td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #aaaaaa; display: block; margin: auto;"></div></td>
			<td>{0.5, 0.5, 0.5}</td>
		</tr>
		<tr>
			<td>Black<br><i>(GM/DM)</i></td>
			<td><div style="height: 100px; width: 100px; border-style: solid; border-width: 1px; background-color: #191919; display: block; margin: auto;"></div></td>
			<td>{0.25, 0.25, 0.25}</td>
		</tr>
	</tbody>
</table>
