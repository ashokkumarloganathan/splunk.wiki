# 🪄 Splunk Universal Forwarder Installation and Setup (Windows)</span></span><span>

This guide explains how to install and configure the </span><span><span class="hljs-strong">**Splunk Universal Forwarder (UF)**</span></span><span> on Windows to forward logs to a Splunk Indexer or Deployment Server.

---

## 📥 Step 1: Download the Universal Forwarder</span></span><span>

* Visit the official Splunk Universal Forwarder download page: https://www.splunk.com/en_us/download/universal-forwarder.html</span></span><span>](</span><span><span class="hljs-link">https://www.splunk.com/en_us/download/universal-forwarder.html</span></span><span>)
* Choose Windows 64-bit MSI Installer
* Download the installer on your Windows host.

---

## ⚙️ Step 2: Install the Universal Forwarder</span></span><span>

You can install via </span><span><span class="hljs-strong">**GUI**</span></span><span> or </span><span><span class="hljs-strong">**Command Line**</span></span><span>.

### Option 1: GUI Installation</span></span><span>

</span><span><span class="hljs-bullet">1.</span></span><span> Run the </span><span><span class="hljs-code">`.msi`</span></span><span> installer as </span><span><span class="hljs-strong">**Administrator**</span></span><span>.  
</span><span><span class="hljs-bullet">2.</span></span><span> Accept the license agreement.  
</span><span><span class="hljs-bullet">3.</span></span><span> Choose installation folder (default:  
   </span><span><span class="hljs-code">`C:\Program Files\SplunkUniversalForwarder`</span></span><span>).  
</span><span><span class="hljs-bullet">4.</span></span><span> Choose the service account (Local System or dedicated).  
</span><span><span class="hljs-bullet">5.</span></span><span> Set the </span><span><span class="hljs-strong">**admin username and password**</span></span><span>.  
</span><span><span class="hljs-bullet">6.</span></span><span> Finish installation.

---

### Option 2: Command Line (Silent Install)</span></span><span>

Run this from an </span><span><span class="hljs-strong">**elevated Command Prompt**</span></span><span>:

```cmd
msiexec /i splunkforwarder-9.2.0-x64-release.msi AGREETOLICENSE=Yes SPLUNKUSERNAME=admin SPLUNKPASSWORD=YourPassword RECEIVING_INDEXER="192.168.1.10:9997" SERVICESTARTTYPE=auto /quiet
```
</span></span></span></code></div></div></pre>
<ul data-start="1412" data-end="1486">
<li data-start="1412" data-end="1486">
<p data-start="1414" data-end="1486">Replace <code data-start="1422" data-end="1441">192.168.1.10:9997</code> with your <strong data-start="1452" data-end="1485">indexer IP and receiving port</strong>.</p>
</li>
</ul>
<hr data-start="1488" data-end="1491">
<h2 data-start="1493" data-end="1534">🚀 Step 3: Start the Forwarder Service</h2>
<p data-start="1536" data-end="1554">Start the service:</p>
<pre class="overflow-visible!" data-start="1555" data-end="1591"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cmd"><span>net start SplunkForwarder
</span></code></div></div></pre>
<p data-start="1593" data-end="1606">Check status:</p>
<pre class="overflow-visible!" data-start="1607" data-end="1642"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cmd"><span>sc query SplunkForwarder
</span></code></div></div></pre>
<hr data-start="1644" data-end="1647">
<h2 data-start="1649" data-end="1701">🔧 Step 4: Configure Outputs (Forward to Indexer)</h2>
<p data-start="1703" data-end="1739">Edit the outputs configuration file:</p>
<pre class="overflow-visible!" data-start="1740" data-end="1819"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>C:\Program Files\SplunkUniversalForwarder\etc\</span><span><span class="hljs-keyword">system</span></span><span>\</span><span><span class="hljs-keyword">local</span></span><span>\outputs.conf
</span></span></code></div></div></pre>
<p data-start="1821" data-end="1843">Example configuration:</p>
<pre class="overflow-visible!" data-start="1844" data-end="1994"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[tcpout]</span></span><span>
</span><span><span class="hljs-attr">defaultGroup</span></span><span> = default-autolb-group

[tcpout:default-autolb-group]</span></span><span>
</span><span><span class="hljs-attr">server</span></span><span> = </span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">1.10</span></span><span>:</span><span><span class="hljs-number">9997</span></span><span>

[tcpout-server://192.168.1.10:9997]</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1996" data-end="2016">Restart the service:</p>
<pre class="overflow-visible!" data-start="2017" data-end="2078"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cmd"><span>net stop SplunkForwarder
net start SplunkForwarder
</span></code></div></div></pre>
<hr data-start="2080" data-end="2083">
<h2 data-start="2085" data-end="2114">📄 Step 5: Add Data Inputs</h2>
<p data-start="2116" data-end="2199">The forwarder can collect logs like <strong data-start="2152" data-end="2174">Windows Event Logs</strong> or <strong data-start="2178" data-end="2198">file/folder data</strong>.</p>
<h3 data-start="2201" data-end="2233">Option 1: Windows Event Logs</h3>
<p data-start="2235" data-end="2240">Edit:</p>
<pre class="overflow-visible!" data-start="2241" data-end="2319"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>C:\Program Files\SplunkUniversalForwarder\etc\</span><span><span class="hljs-keyword">system</span></span><span>\</span><span><span class="hljs-keyword">local</span></span><span>\inputs.conf
</span></span></code></div></div></pre>
<p data-start="2321" data-end="2329">Example:</p>
<pre class="overflow-visible!" data-start="2330" data-end="2451"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[WinEventLog:Application]</span></span><span>
</span><span><span class="hljs-attr">disabled</span></span><span> = </span><span><span class="hljs-number">0</span></span><span>

[WinEventLog:System]</span></span><span>
</span><span><span class="hljs-attr">disabled</span></span><span> = </span><span><span class="hljs-number">0</span></span><span>

[WinEventLog:Security]</span></span><span>
</span><span><span class="hljs-attr">disabled</span></span><span> = </span><span><span class="hljs-number">0</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2453" data-end="2456">
<h3 data-start="2458" data-end="2496">Option 2: Monitor a Folder or File</h3>
<p data-start="2498" data-end="2519">Add to the same file:</p>
<pre class="overflow-visible!" data-start="2520" data-end="2604"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[monitor://C:\Logs]</span></span><span>
</span><span><span class="hljs-attr">sourcetype</span></span><span> = windows:log
</span><span><span class="hljs-attr">index</span></span><span> = winlogs
</span><span><span class="hljs-attr">disabled</span></span><span> = </span><span><span class="hljs-number">0</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2606" data-end="2624">Restart forwarder:</p>
<pre class="overflow-visible!" data-start="2625" data-end="2686"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cmd"><span>net stop SplunkForwarder
net start SplunkForwarder
</span></code></div></div></pre>
<hr data-start="2688" data-end="2691">
<h2 data-start="2693" data-end="2727">🖥️ Step 6: Verify from Indexer</h2>
<p data-start="2729" data-end="2754">On your <strong data-start="2737" data-end="2748">Indexer</strong>, run:</p>
<pre class="overflow-visible!" data-start="2755" data-end="2793"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>splunk list forward-server
</span></span></code></div></div></pre>
<p data-start="2795" data-end="2846">You should see your forwarder listed as <strong data-start="2835" data-end="2845">Active</strong>.</p>
<hr data-start="2848" data-end="2851">
<h2 data-start="2853" data-end="2906">🧠 Step 7: (Optional) Connect to Deployment Server</h2>
<p data-start="2908" data-end="2981">If you use a <strong data-start="2921" data-end="2949">Splunk Deployment Server</strong> to manage forwarders centrally:</p>
<p data-start="2983" data-end="3009">Run this on the forwarder:</p>
<pre class="overflow-visible!" data-start="3010" data-end="3086"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cmd"><span>splunk set deploy-poll 192.168.1.20:8089 -auth admin:YourPassword
</span></code></div></div></pre>
<p data-start="3088" data-end="3101">Then restart:</p>
<pre class="overflow-visible!" data-start="3102" data-end="3127"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cmd"><span>splunk restart
</span></code></div></div></pre>
<hr data-start="3129" data-end="3132">
<h2 data-start="3134" data-end="3164">✅ Step 8: Verify Connection</h2>
<p data-start="3166" data-end="3187">Check forwarder logs:</p>
<pre class="overflow-visible!" data-start="3188" data-end="3264"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>C:\Program Files\SplunkUniversalForwarder\var\</span><span><span class="hljs-built_in">log</span></span><span>\splunk\splunkd.</span><span><span class="hljs-built_in">log</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3266" data-end="3275">Look for:</p>
<pre class="overflow-visible!" data-start="3276" data-end="3304"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Connected </span><span><span class="hljs-selector-tag">to</span></span><span> indexer
</span></span></code></div></div></pre>
<p data-start="3306" data-end="3313">Or run:</p>
<pre class="overflow-visible!" data-start="3314" data-end="3351"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-cmd"><span>splunk list forward-server
</span></code></div></div></pre>
<hr data-start="3353" data-end="3356">
<h2 data-start="3358" data-end="3369">🧩 Notes</h2>
<ul data-start="3371" data-end="3571">
<li data-start="3371" data-end="3447">
<p data-start="3373" data-end="3447">Default installation path:<br data-start="3399" data-end="3402">
<code data-start="3404" data-end="3447">C:\Program Files\SplunkUniversalForwarder</code></p>
</li>
<li data-start="3448" data-end="3481">
<p data-start="3450" data-end="3481">Default management port: <code data-start="3475" data-end="3481">8089</code></p>
</li>
<li data-start="3482" data-end="3524">
<p data-start="3484" data-end="3524">Default receiving port (Indexer): <code data-start="3518" data-end="3524">9997</code></p>
</li>
<li data-start="3525" data-end="3571">
<p data-start="3527" data-end="3571">UF runs as <code data-start="3538" data-end="3555">SplunkForwarder</code> Windows service</p>
</li>
</ul>
<hr data-start="3573" data-end="3576">