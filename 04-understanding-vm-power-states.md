Power States of a Virtual Machine (VM)
A virtual machine (VM) has different power states that define whether it is running, stopped, paused, or saved. These states help manage system resources and VM operations.
1. Powered On
- The virtual machine is running.
- The guest operating system is active.
- Users can access applications and perform tasks.
- CPU, RAM, and other allocated resources are being used.
![alt text](image.png)



2. Powered Off
- The virtual machine is completely shut down.
- The guest operating system is not running.
- CPU and RAM resources are released.
- The VM can be started again whenever required.
![alt text](image-2.png)




3. Suspended
- The virtual machine is temporarily paused.
- Its current state is saved so that work can resume later.
- It does not need to perform a normal shutdown.
- Resuming restores the VM to its previous working state. 
![alt text](image-1.png)          



4. Paused
- The virtual machine's execution is temporarily stopped.
- Its current memory state is retained.
- The VM does not execute instructions until resumed.
- It can continue from where it was paused.




5. Saved State
- The current state of the virtual machine, including its memory contents, is saved to storage.
- The VM can be closed without losing its current session.
- When restarted, it resumes from the saved state rather than booting from the beginning.





6. Reset
- The virtual machine is restarted immediately.
- It is similar to pressing the physical computer's reset button.
- Unsaved data may be lost.
- The guest operating system starts again from the boot process.
