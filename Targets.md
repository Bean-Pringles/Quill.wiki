<h1>Targets:</h1>

<ul>
 <li>Compiled LLVM IR (default, no flag)</li>
 <li>Zip Folder (Zipped up .exe, -target=zip flag)</li>
 <li>LLVM IR (-target=ir flag)</li>
 <li>Batch (-target=batch flag)</li>
</ul>

<h3>Compiled LLVM IR<h3>
<p>Compiled exe, is automatically routed through IR and compiled by LLVM. No target flag is passed when compiling to it.</p>

<h3>Zip File<h3>
<p>The Zipped up exe, automatically routed through IR, compiled by LLVM, and zipped by tar (Windows) or zip (Linux/MacOS). Passed through the flag:</p>

```Shell
-target=zip
```

<h3>LLVM IR</h3>
<p> Like the compiled LLVM IR, but stops at the compiling benchmark. Passed through the flag:

```Shell
-target=ir
```

<h3>Batch</h3>
<p>Compiled to the batch target, and is passed through the flag:</p>

```Shell
-target=batch
```

<h3>Python</h3>
<p>Compiled to the Python target, and is passed through the flag:</p>

```Shell
-target=python
```

<h3>Rust</h3>
<p>Compiled to the rust target, and is passed through the flag:</p>

```Shell
-target=rust
```