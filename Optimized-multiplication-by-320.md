At address 0x25F90 you can find this piece of code:

```asm
CMP        BX,0xc8
JC         LAB_2000_5f99
MOV        BX,0xc7
LAB_2000_5f99:
XCHG       BL,BH
MOV        DI,BX
SHR        DI,1
SHR        DI,1
ADD        DI,BX
XCHG       BL,BH
ADD        DI,DX
ADD        DI,word ptr CS:[01A3]
RET
```

Ghidra decompiler is only partially helpful at making sense of what is happening here
```C
void UndefinedFunction_2000:5f90(void)
{
  int in_DX;
  uint in_BX;
  uint uVar1;
  
  if (199 < in_BX) {
    in_BX = 199;
  }
  uVar1 = CONCAT11((char)in_BX,(char)(in_BX >> 8));
  return (uVar1 >> 2) + uVar1 + in_DX + DAT_2000_01a3;
}
```

This function is actually converting 2D x/y coordinates to a linear array index (like video ram).
- BX is the y coordinate
- DX is the x coordinate
- The result is returned in DI.
Here is my understanding of the code:
```asm
; BX is the Y coordinate, make sure that it < 200 (if more, jump will not happen and it will be set to 199)
CMP        BX,0xc8
JC         LAB_2000_5f99
MOV        BX,0xc7
LAB_2000_5f99:
; Thanks to the condition, BX is guaranteed to be an 8bit value with the upper bits all 0.
; So this XCHG instruction is equivalent to BX = BX << 8.
; XCHG takes only 4 cycles vs 16 if this was done via an SHL on a 8086.
XCHG       BL,BH
; After those 3 instructions, DI = original BX << 6
MOV        DI,BX
SHR        DI,1
SHR        DI,1
; After the add:
; DI = (original BX << 6) + (original BX << 8)
; => DI = original BX * 64 + original BX * 256 
; => DI = original BX * 320
; This is far more efficient on a 8086 than doing a MUL which takes ~ 130 cycles
ADD        DI,BX
; Restore BX to the actual Y coordinate
XCHG       BL,BH
; DX is the X coordinate, add it
ADD        DI,DX
; CS:[01A3] is a global offset for video buffer indexes
ADD        DI,word ptr CS:[01A3]
RET
```

Here is my java implementation
```java
  private Runnable setDiFromXYCordsDxBx_0x2538_0xC10_0x25F90() {
    int x = state.getDX();
    int y = state.getBX();
    int offset = vgaDriverGlobals.getVgaOffset01A3();
    if (y >= 200) {
      y = 199;
    }
    int res = 320 * y + x + offset;
    state.setDI(res);
    return nearRet();
  }
```

Since it's in java now it's easy to play with it in the reimplementation and see what happens. Here is the game with the global offset forced to 160:
[[Optimized-multiplication-by-320-global-offset-160.png]]