Welcome to the qulacs-visualizer wiki!

## Architecture

![qulacsvis-Architecture](https://user-images.githubusercontent.com/43127622/222358628-11ccdba6-19e5-4e1c-abe9-3a592bdee2de.png)

## CircuitParser

![qulacsvis-CircuitParser](https://user-images.githubusercontent.com/43127622/222378151-b1c40f5c-83c5-4b72-87e8-78dc5fa2be07.png)

## MPLCircuitDrawer

### Debug view

`MPLCircuitDrawer.draw()` method takes `debug` argument.

```py
    def draw(
        self, *, debug: bool = False, filename: Optional[str] = None
    ) -> matplotlib.figure.Figure:
```

If `debug` is `True`, the axis can be displayed. This will help you in your debugging.


### qubit, layer

![qulacsvis-MPLCircuitDrawer (3)](https://user-images.githubusercontent.com/43127622/223631278-0d46da19-64de-4a13-abd0-9b651dea274b.png)

### GATE_DEFAULT_{WIDTH, HEIGHT}

![qulacsvis-MPLCircuitDrawer (1)](https://user-images.githubusercontent.com/43127622/222383153-2581b32a-3525-4d0c-be07-2a0dd9442045.png)

### GATE_MARGIN_{TOP, BOTTOM, LEFT, RIGHT}

![qulacsvis-MPLCircuitDrawer (4)](https://user-images.githubusercontent.com/43127622/223658597-f596d0df-c02d-49ed-bb97-ddca1d341df5.png)