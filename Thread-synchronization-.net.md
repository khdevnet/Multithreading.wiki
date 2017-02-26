# **Thread synchronization** 
used to prevent corruption when multiple threads access shared data at the same time

<p>
<ul>
  <li> <b>livelock</b> - if thread blocking using a user-mode construct and the thread is running on a CPU forever; </li>
  <li> <b>deadlock</b> - if thread blocking using a kernel-mode construct, the thread is blocked forever.</li>
</ul>

deadlock - is always preferable to a livelock, because a livelock wastes both CPU time and memory (the thread’s stack, etc.), whereas a deadlock wastes only memory.
</p>

# Primitive Thread Synchronization Constructs

There are two kinds of primitive constructs: 
<ul>
  <li>1. user-mode 
   <ul>
     <li> Pros:
	  <ul>
        <li>they are significantly faster because they use special CPU instructions to coordinate threads.</li>
		<li>block the thread for an incredibly short period of time.</li>
	  </ul>
	 </li>
     <li> Cons:
         <ul>
          <li> Windows operating system never detects that a thread is blocked the thread pool will not create a new thread to replace the temporarily blocked thread</li>
		 </ul>
     </li>
  </ul>
  </li>
<li>2. kernel-mode 
    <ul>
      <li> Pros:
       <ul>
        <li>  when resource is using by another thread it can block the thread which want to get the access, so that it is     no longer wasting CPU time. 
        </li>
       </ul>
      </li>
      <li>Cons:
         <ul>
          <li>they are slower because they use the operating system kernel(Having threads transition from user mode to kernel mode and back incurs a big performance hit).
          </li>
         </ul>
</li>
</ul>
</li>
</ul>