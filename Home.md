<h1 data-start="90" data-end="136">Wiki: MIL-1553 Library for Arduino (BC ↔ RT)</h1>
<h2 data-start="138" data-end="149">Overview</h2>
<p data-start="150" data-end="510">This library implements a simplified version of the <strong data-start="202" data-end="218">MIL-STD-1553</strong> protocol for use in <strong data-start="239" data-end="286">educational projects and student satellite</strong>.<br data-start="287" data-end="290">
It enables communication between a <strong data-start="325" data-end="348">Bus Controller (BC)</strong> and one or more <strong data-start="365" data-end="390">Remote Terminals (RT)</strong> using <strong data-start="397" data-end="427">I²C as the transport layer</strong>, while the architecture is designed to be extended to other media in the future.</p>
<p data-start="512" data-end="682">The goal is to <strong data-start="527" data-end="572">teach students the basic concepts of 1553</strong> (command word, data word, subaddresses, master/slave control) without requiring professional 1553 hardware.</p>
<hr data-start="684" data-end="687">
<h2 data-start="689" data-end="705">Current Scope</h2>
<ul data-start="707" data-end="1163">
<li data-start="707" data-end="766">
<p data-start="709" data-end="766">Implementation of <strong data-start="727" data-end="744">Command Words</strong> and <strong data-start="749" data-end="763">Data Words</strong>.</p>
</li>
<li data-start="767" data-end="827">
<p data-start="769" data-end="827">Can <strong data-start="773" data-end="812">send and receive a single data word</strong> per command.</p>
</li>
<li data-start="828" data-end="892">
<p data-start="830" data-end="892">Supports <strong data-start="839" data-end="858">32 subaddresses</strong> per RT and <strong data-start="870" data-end="889">32 RT addresses</strong>.</p>
</li>
<li data-start="893" data-end="1004">
<p data-start="895" data-end="929"><strong data-start="895" data-end="927">Implemented message formats:</strong></p>
<ul data-start="932" data-end="1004">
<li data-start="932" data-end="963">
<p data-start="934" data-end="963">BC → RT (command with data)</p>
</li>
<li data-start="966" data-end="1004">
<p data-start="968" data-end="1004">RT → BC (BC requests data from RT)</p>
</li>
</ul>
</li>
<li data-start="1005" data-end="1034">
<p data-start="1007" data-end="1034"><strong data-start="1007" data-end="1027">Transport layer:</strong> I²C.</p>
</li>
<li data-start="1035" data-end="1163">
<p data-start="1037" data-end="1060"><strong data-start="1037" data-end="1058">Pending features:</strong></p>
<ul data-start="1063" data-end="1163">
<li data-start="1063" data-end="1111">
<p data-start="1065" data-end="1111">Status Word response is not yet implemented.</p>
</li>
<li data-start="1114" data-end="1163">
<p data-start="1116" data-end="1163">RT → RT communication is not yet implemented.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1165" data-end="1168">
<h2 data-start="1170" data-end="1204">Transport Layer: <code data-start="1190" data-end="1204">TransportI2C</code></h2>
<ul data-start="1206" data-end="1752">
<li data-start="1206" data-end="1253">
<p data-start="1208" data-end="1253">Abstracts the physical bus (currently I²C).</p>
</li>
<li data-start="1254" data-end="1405">
<p data-start="1256" data-end="1282"><strong data-start="1256" data-end="1280">BC (master) methods:</strong></p>
<ul data-start="1285" data-end="1405">
<li data-start="1285" data-end="1339">
<p data-start="1287" data-end="1339"><code data-start="1287" data-end="1312">sendWord(uint16_t word)</code> → sends a word to an RT.</p>
</li>
<li data-start="1342" data-end="1405">
<p data-start="1344" data-end="1405"><code data-start="1344" data-end="1373">receiveWord(uint16_t &amp;word)</code> → requests a word from an RT.</p>
</li>
</ul>
</li>
<li data-start="1406" data-end="1606">
<p data-start="1408" data-end="1433"><strong data-start="1408" data-end="1431">RT (slave) methods:</strong></p>
<ul data-start="1436" data-end="1606">
<li data-start="1436" data-end="1511">
<p data-start="1438" data-end="1511"><code data-start="1438" data-end="1467">getLastWord(uint16_t &amp;word)</code> → retrieves the last word sent by the BC.</p>
</li>
<li data-start="1514" data-end="1606">
<p data-start="1516" data-end="1606"><code data-start="1516" data-end="1548">prepareResponse(uint16_t word)</code> → prepares the word to be sent when the BC requests it.</p>
</li>
</ul>
</li>
<li data-start="1607" data-end="1752">
<p data-start="1609" data-end="1637">Internally uses callbacks:</p>
<ul data-start="1640" data-end="1752">
<li data-start="1640" data-end="1691">
<p data-start="1642" data-end="1691"><code data-start="1642" data-end="1660">Wire.onReceive()</code> → receives commands or data.</p>
</li>
<li data-start="1694" data-end="1752">
<p data-start="1696" data-end="1752"><code data-start="1696" data-end="1714">Wire.onRequest()</code> → automatically responds to the BC.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1754" data-end="1757">
<h2 data-start="1759" data-end="1776">MIL-1553 Layer</h2>
<h3 data-start="1778" data-end="1801">Bus Controller (BC)</h3>
<ul data-start="1803" data-end="2060">
<li data-start="1803" data-end="2060">
<p data-start="1805" data-end="1820">Main methods:</p>
<ul data-start="1823" data-end="2060">
<li data-start="1823" data-end="1865">
<p data-start="1825" data-end="1865"><code data-start="1825" data-end="1834">begin()</code> → initializes the transport.</p>
</li>
<li data-start="1868" data-end="1926">
<p data-start="1870" data-end="1926"><code data-start="1870" data-end="1900">sendCommand(CommandWord cmd)</code> → sends a command word.</p>
</li>
<li data-start="1929" data-end="1989">
<p data-start="1931" data-end="1989"><code data-start="1931" data-end="1956">sendData(DataWord data)</code> → sends a data word to the RT.</p>
</li>
<li data-start="1992" data-end="2060">
<p data-start="1994" data-end="2060"><code data-start="1994" data-end="2023">requestData(uint16_t &amp;word)</code> → requests a data word from an RT.</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2062" data-end="2086">Remote Terminal (RT)</h3>
<ul data-start="2088" data-end="2795">
<li data-start="2088" data-end="2577">
<p data-start="2090" data-end="2105">Main methods:</p>
<ul data-start="2108" data-end="2577">
<li data-start="2108" data-end="2150">
<p data-start="2110" data-end="2150"><code data-start="2110" data-end="2119">begin()</code> → initializes the transport.</p>
</li>
<li data-start="2153" data-end="2262">
<p data-start="2155" data-end="2262"><code data-start="2155" data-end="2165">listen()</code> → checks for new commands from the BC and processes received data or prepares data to be sent.</p>
</li>
<li data-start="2265" data-end="2338">
<p data-start="2267" data-end="2338"><code data-start="2267" data-end="2284">hasNewMessage()</code> → returns true if a new BC→RT message is available.</p>
</li>
<li data-start="2341" data-end="2414">
<p data-start="2343" data-end="2414"><code data-start="2343" data-end="2357">getMessage()</code> → retrieves the received message and marks it as read.</p>
</li>
<li data-start="2417" data-end="2498">
<p data-start="2419" data-end="2498"><code data-start="2419" data-end="2451">setTxBuffer(subAddress, value)</code> → sets the data that will be sent to the BC.</p>
</li>
<li data-start="2501" data-end="2577">
<p data-start="2503" data-end="2577"><code data-start="2503" data-end="2528">getTxBuffer(subAddress)</code> → retrieves the current value of a subaddress.</p>
</li>
</ul>
</li>
<li data-start="2579" data-end="2795">
<p data-start="2581" data-end="2594">Internally:</p>
<ul data-start="2597" data-end="2795">
<li data-start="2597" data-end="2630">
<p data-start="2599" data-end="2630">Decodes the <strong data-start="2611" data-end="2627">Command Word</strong>.</p>
</li>
<li data-start="2633" data-end="2698">
<p data-start="2635" data-end="2698">For BC→RT commands, stores the received data in <code data-start="2683" data-end="2695">_rxMessage</code>.</p>
</li>
<li data-start="2701" data-end="2795">
<p data-start="2703" data-end="2795">For RT→BC commands, prepares the data in <code data-start="2744" data-end="2755">_txBuffer</code> for response when the BC requests it.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2797" data-end="2800">
<h2 data-start="2802" data-end="2822">Included Examples</h2>
<h3 data-start="2824" data-end="2848">1. RT (Arduino Nano)</h3>
<ul data-start="2850" data-end="3022">
<li data-start="2850" data-end="2887">
<p data-start="2852" data-end="2887">Listens for commands from the BC.</p>
</li>
<li data-start="2888" data-end="2910">
<p data-start="2890" data-end="2910">Stores BC→RT data.</p>
</li>
<li data-start="2911" data-end="2950">
<p data-start="2913" data-end="2950">Prepares data to respond to the BC.</p>
</li>
<li data-start="2951" data-end="3022">
<p data-start="2953" data-end="3022">Example usage: receive a BC data word and update a subaddress buffer.</p>
</li>
</ul>
<h3 data-start="3024" data-end="3047">2. BC (Arduino Uno)</h3>
<ul data-start="3049" data-end="3166">
<li data-start="3049" data-end="3088">
<p data-start="3051" data-end="3088">Sends a command with data to an RT.</p>
</li>
<li data-start="3089" data-end="3119">
<p data-start="3091" data-end="3119">Requests data from the RT.</p>
</li>
<li data-start="3120" data-end="3166">
<p data-start="3122" data-end="3166">Prints the BC→RT and RT→BC flow on Serial.</p>
</li>
</ul>
<hr data-start="3168" data-end="3171">
<h2>Resource Usage on Arduino</h2>
<table>
  <thead>
    <tr>
      <th>Board</th>
      <th>Program Size</th>
      <th>Global Variables</th>
      <th>Local Variables</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Arduino Uno</td>
      <td>4860 B (15%)</td>
      <td>535 B (26%)</td>
      <td>1513 B</td>
    </tr>
    <tr>
      <td>Arduino Nano</td>
      <td>5026 B (16%)</td>
      <td>549 B (26%)</td>
      <td>1499 B</td>
    </tr>
  </tbody>
</table>

</div></div>
