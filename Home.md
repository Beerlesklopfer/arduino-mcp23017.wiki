# Public Member Functions

**MCP23017(uint8_t address, TwoWire &bus=Wire)**

**void init()**
deprecated, for backward compability only

**void begin(uint8_t pullup_a=0x00, uint8_t pullup_b=0x00)**

**void portMode(MCP23017_PORT port, uint8_t modes, uint8_t pullups=0xff, uint8_t inverteds=0x00)**

**void pinMode(uint8_t pin, uint8_t mode, bool inverted=false)**

**void digitalWrite(uint8_t pin, uint8_t state)**

**uint8_t digitalRead(uint8_t pin)**

**void writePort(MCP23017_PORT port, uint8_t values)**

**void write(uint16_t values)**

**uint8_t readPort(MCP23017_PORT port)**

**uint16_t read()**

**void writeRegister(MCP23017_REGISTER reg, uint8_t value)**

**void writeRegister(MCP23017_REGISTER reg, uint8_t portA, uint8_t portB)**

**uint8_t readRegister(MCP23017_REGISTER reg)**

**void readRegister(MCP23017_REGISTER reg, uint8_t &portA, uint8_t &portB)**

**void interruptMode(MCP23017_INTMODE intMode)**

**void interrupt(MCP23017_PORT port, uint8_t mode) **

**void disableInterrupt(MCP23017_PORT port)**

**void interruptedBy(uint8_t &portA, uint8_t &portB)**
 
**void clearInterrupts()**

**void clearInterrupts(uint8_t &portA, uint8_t &portB)**

