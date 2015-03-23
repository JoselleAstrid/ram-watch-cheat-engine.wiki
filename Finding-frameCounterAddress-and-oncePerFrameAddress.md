These are memory addresses that you set in `dolphin.lua`. The addresses depend on the exact Dolphin version, which is why you have to find/configure them yourself.

If you decide that you don't need these addresses, you can leave them as `nil`:

    local frameCounterAddress = nil
    local oncePerFrameAddress = nil

## Do you need to set these addresses?

If you are using the layouts as-is, without substantially changing the code, then you can just run the script and see if you get an error telling you to set these addresses. (Note: The latest Lua error appears BELOW previous errors in the Lua Engine window.)

If you are editing the code, you might want an idea of what the addresses are used for:

### frameCounterAddress

* If you want to display something like the change in your position between frames n and n+1, then the code probably needs to know Dolphin's frame count to report it accurately.
* If your Lua script is refreshed based on a Cheat Engine timer, defining this will reduce CPU usage when emulation is paused or running slowly. This isn't required for any layout, it's just an optional feature that automatically kicks in if this address is defined.

### oncePerFrameAddress

* Defining this is needed if your Lua script is refreshed on a breakpoint. Using breakpoints ensures that the Lua script refreshes exactly once per game frame. However, breakpoints also hurt emulation performance.

## How to find the addresses

Finding the oncePerFrameAddress involves finding the frameCounterAddress first, so these instructions will go over how to find both of them (frameCounterAddress, then oncePerFrameAddress).

First go to Cheat Engine's Edit menu, then Settings. Go to Scan Settings. Make sure MEM_IMAGE is checked. (Note that you might as well have MEM_PRIVATE and MEM_MAPPED checked as well; MEM_MAPPED is also important for Dolphin use.)

Start your game in Dolphin, then pause the emulation. Make sure the game isn't in the middle of loading anything. Now in the Cheat Engine main window, select Value Type of "4 Bytes", and a Scan Type of "Unknown initial value". Do a New Scan. Once it's finished, you shouldn't see any scan results yet; that's normal.

Now go to Dolphin and advance your game by 5 frames. Go back to Cheat Engine, change the Scan Type to "Increased value by ...", type `5` in the Value box, and click Next Scan. Repeat this process a couple more times, possibly using different numbers of frames as well. Eventually the results should be narrowed down a fair bit.

Now pick an address from the results list. Try to get a green address, as that is a static address which should not change as long as you're using the same Dolphin version. Right-click that address and choose "Disassemble this memory region". A Memory Viewer dialog will pop up.

Look near the top of the Memory Viewer dialog and you should see `Dolphin.exe+` followed by a hex address. Use that hex address as the **frameCounterAddress**. (If you don't see `Dolphin.exe`, but rather some kind of DLL, pick a different address from the scan you just did.)

If you can't fully read the hex address because the bottom of the text is cut off, look back at the full address in the scan results. Hopefully, the last 5 digits of this full address should match the last 5 digits of the frameCounterAddress!

Now for the oncePerFrameAddress:
Go back to the main Cheat Engine window. Double-click that frame-counter address to add it to the bottom box. Right-click the address in the bottom box, and choose "Find out what writes to this address". Choose Yes if you get a Confirmation dialog. Then another dialog will pop up.

Now advance your Dolphin game by 5 frames again. Hopefully an entry will appear in the dialog that just popped up, with the number 5 in the Count column (if not, try a different address). Click the Stop button.

Right-click that entry and choose "Show this address in the disassembler". Again, look at the top of the dialog to find `Dolphin.exe+` followed by a hex address. Use that hex address as the **oncePerFrameAddress**.

### Example values

Since addresses are written in hex, make sure you have the `0x` before the actual number.

Dolphin 4.0-2826:

    local frameCounterAddress = 0x00C18D88
    local oncePerFrameAddress = 0x004AD770

Dolphin 4.0-4191:

    local frameCounterAddress = 0x00C3C838
    local oncePerFrameAddress = 0x004AD2DB