<h2>Mutable Variables</h2>
<p>To declare a variable, you must use the let keyword:</p>
<pre><code class="lang-Quill"><span class="hljs-keyword">let</span> <span class="hljs-symbol">&lt;varname&gt;</span>: <span class="hljs-symbol">&lt;type&gt;</span> = <span class="hljs-symbol">&lt;value&gt;</span>
</code></pre>
<p>For example, creating the variable x with the value of 3 you would do:</p>
<pre><code class="lang-Quill"><span class="hljs-keyword">let</span> x: <span class="hljs-attr">i32</span> = <span class="hljs-number">3</span>
</code></pre>
<p>To declare a string, y, with a value of &quot;Hello, World!&quot; you would do:</p>
<pre><code class="lang-Quill"><span class="hljs-keyword">let</span> y: <span class="hljs-keyword">string</span> = <span class="hljs-string">"Hello, World!"</span>
</code></pre>
<p>The variable types supported are:</p>

<ui> 
 <li>String</li>
 <li>i32</li>
 <li>i64</li>
 <li>float</li>
 <li>string</li>
</ui>

<h2>Immutable Varibles</h2>
<p>To declare an immutable variable, you use the keyword const. It has the same syntax as the let command, except the main keyword.</p>
<pre><code class="lang-Quill"><span class="hljs-keyword">const</span> x: <span class="hljs-attr">i32</span> = <span class="hljs-number">3</span>
</code></pre>