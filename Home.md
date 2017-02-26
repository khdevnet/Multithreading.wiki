# **Thread synchronization** 
used to prevent corruption when multiple threads access shared data at the same time
<p>
In concurrent programming, concurrent accesses to shared resources can lead to unexpected or erroneous behavior, so parts of the program where the shared resource is accessed is protected. This protected section is the <b>critical section </b> or critical region. It cannot be executed by more than one process
</p>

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
  <li><b>1. user-mode </b>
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
<li><b> 2. kernel-mode </b>
    <ul>
      <li> Pros:
       <ul>
 <li> When a kernel-mode construct detects contention on a resource, Windows blocks the losing
thread so that it is not spinning on a CPU, wasting processor resources.</li>
 <li>can synchronize native and managed threads with each other.</li>
 <li>can synchronize threads running in different processes on the same
machine.</li>
 <li>can have security applied to them to prevent unauthorized accounts
from accessing them.</li>
 <li> A thread can block until all kernel-mode constructs in a set are available or until any one
kernel-mode construct in a set has become available.</li>
 <li> A thread can block on a kernel-mode construct specifying a timeout value; if the thread can’t
have access to the resource it wants in the specified amount of time, then the thread is unblocked
and can perform other tasks.</li>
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