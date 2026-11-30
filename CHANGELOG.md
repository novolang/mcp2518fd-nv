# Changelog

## 0.2.3 — 2026-11-30

### Changed

- The eight reads of a little-endian 32-bit word out of an `SpiBuf` call `bytes.read_u32_le` in place of the private `word_at`, which is removed. No signature and no answer changed. The package needs novo 0.26.7 or later, whose reader over a `Vec[u8; N]` links smaller than the shifts: the image of `examples/can_fd_echo.nv`, flash total, before and after, is 18,980 and 18,916 bytes on nrf52840-dk, 19,976 and 19,912 on nrf54lm20-dk and 18,128 and 18,064 on nrf52-qemu.

## 0.2.2 — 2026-11-29

The package asks for devices-nv ^0.4.1 and novo 0.26.3 or later, for the interrupt-level read that devices-nv holds and the minimum that the standard library holds.

### Changed

- `tdc_bits` and `spi_hz_for` hold their values with `math.min`, and `irq_level_of` reads the line with `dev_bus.wiring_irq_level`.  No signature and no answer changed.
- `word_at` keeps its body: `bytes.read_u32_le` over an `SpiBuf` makes the image of `examples/can_fd_echo.nv` 20 bytes larger on nrf54lm20-dk and on nrf52-qemu.
- The package keeps `FdLink` and its own `reg_read` and `reg_write`: the part frames each register access as an instruction over `link_xfer`, with 32-bit registers, so `RegPort` does not apply.
- Image size of `examples/can_fd_echo.nv`, flash total, before and after: 18,980 bytes on nrf52840-dk, 19,976 on nrf54lm20-dk and 18,144 on nrf52-qemu, equal in each.

## 0.2.1 — 2026-11-27

`examples/can_fd_echo.nv` says in a comment why the `push` calls that fill the frame drop their `Result`: the 12 bytes fit the buffer.  The test double `FakeSpi.read` in `tests/mcp2518fd_tests.nv` returns its empty list without a `system` block: a function of a file in `tests/` that names no `@tier` is checked at `app`, which refuses the block (E4000), so `novo test` ran no test.  The 89 tests pass.  No signature of the package and no line of `src/` changed.

## 0.2.0 — 2026-11-12

The release depends on devices-nv 0.4.0, embedded-hal-nv 0.4.0 and can-nv 0.1.4.

The inherent stand-ins for the controller's FD frame, filters and interrupt
flags are now the `CanBus` methods embedded-hal-nv 0.4.0 added:

- `open_fd(nominal_bps, data_bps, mode)` is new: Normal CAN FD mode or
  internal loopback with a data phase.  The module functions are
  `open_fd_simple` and `simple_mode`.
- `send_fd(frame, data)` and `receive_fd(var data)` take the trait's
  `CanBusFdFrame`.  The inherent `receive_fd`, which answered `can-nv`'s
  `CanFdFrame` and returned both formats, is gone; the module's `fd_receive`
  still does that, and `fd_header_of` and `bus_fd_of` convert.  The trait's
  `receive_fd` drops a frame in classic format, as `receive` drops one in FD
  format.  `send_fd_in` stays, since it names the queue and the sequence
  number.
- `set_filter(n, id, mask, extended)` and `clear_filter(n)` replace the
  inherent `set_filter(n, id, mask, extended, all_types, fifo)` and
  `clear_filter(n)`.  The trait form matches the identifier width and uses
  receive FIFO 1; `filter_set` keeps `all_types` and the FIFO.
- `send_priority(frame, priority)` is new: priority 0 goes to the transmit
  FIFO and 1 to 31 to the transmit queue (`priority_queue`,
  `send_priority_frame`).
- `interrupt_flags()` and `clear_interrupt_flags(mask)` replace the inherent
  `flags()` and `clear_flags(mask)`.  They use the `CAN_INT_*` bits
  (`can_int_of`, `int_flags_of`), and `interrupt_flags` answers 0, not -1,
  when the part does not answer.  `enable_flags` stays.
- `open_error()` is new.  It reads the part (`open_state`) and cannot recall the
  reason of the last open; `open_cause` maps a code of `open_with` to a
  `CAN_OPEN_*` value.

The example prints `brs=` where it printed `fd=`, since every frame the trait
receives is in FD format.

## 0.1.0

The first release: a driver for Microchip's MCP2518FD external CAN FD
controller on an SPI bus.

- `Mcp2518`, the type a board's device table builds with the board's
  oscillator, implementing embedded-hal-nv's `CanBus` for classic frames, with
  its own methods for FD frames, the filters, the transmit event FIFO, the
  interrupt flags, the GPIO pins and register access.
- The SPI instructions RESET, READ and WRITE as functions over `FdLink`, a
  trait that a type holding a bus implements, and the framing as functions over
  `SpiBus` and `GpioOut`.  The buffers are `Vec[u8; 96]` held by the caller.
- The bring-up: the bus opened at 17/40 of the oscillator and raised once the
  oscillator is ready, Configuration mode requested with ABAT, RESET confirmed
  by CiCON reading its reset value, the oscillator and PLL started and polled,
  IOCON written a byte at a time, ECC enabled and the whole message RAM written
  with zeros, the interrupts enabled, and the mode requested and confirmed.
- The bit timing for the nominal and data phases found from the system clock,
  the rate and the sample point, with the table for 20 and 40 MHz at 500 kbit/s
  and 1 Mbit/s nominal and 2 and 5 Mbit/s data, automatic transmitter delay
  compensation for a data phase of 1 Mbit/s and up, and the rate read back from
  the part.
- A fixed message RAM layout: the transmit event FIFO, the transmit queue, FIFO
  1 as the receive FIFO and FIFO 2 as a transmit FIFO, 1792 of 2048 bytes, with
  the message objects built and decoded as T0, T1, R0 and R1 words.
- Classic and FD frames sent through the queue or the FIFO with a sequence
  number, received through the user address walk and UINC, and the transmit
  events read back.
- Acceptance filters written disabled, read back and enabled; the interrupt
  flags, their enables and their clearing; the error counters and state; the
  GPIO pins; the ECC status and the device ID register.
- `mcp2518fd_irq.Mcp2518Line`, the INT pin as devices-nv's `AsyncDeviceReady`.
- A device program, `examples/can_fd_echo.nv`, and `tests/device_build.sh`,
  which builds it for the nRF52840 DK and the nRF54LM20 DK and runs the
  emulated board's image under QEMU.
- The suite runs over a double of the part and covers every line of `src/`;
  `tests/coverage.sh` measures it.

### Known

- Hardware verification: NOT VERIFIED.  No board carries an MCP2518FD.
- The data sheet read is DS20006027B (December 2020) and the reference manual
  DS20005678E.  The data sheet gives no value for the DEVID register, so the
  driver reads it and tests nothing, and has no `Identifiable`.
- The SPI CRC instructions, sleep and wake-up, time stamping, the bus diagnostic
  registers, other RAM layouts, FIFOs 3 to 31, DeviceNet filtering and the
  transmit bandwidth sharing are not implemented.
- The trait's `open` runs Normal CAN 2.0 mode; a node on a bus with FD frames
  opens with `MCP_MODE_NORMAL_FD` through `open_with`.
- `receive` on the trait drops an FD frame.
- A full transmit event FIFO discards its next event (TEFOVIF) and does not
  stop transmission.
- The device program builds for the nRF52840 DK and the nRF54LM20 DK, which
  drive SPI with SPIM2 and SPIM21: 19,540 and 20,988 bytes of flash.  A reply
  from the part over either bus is NOT VERIFIED.
- `holds` compares a register's read-back through a function of the optional
  and the value, because `reg_read(...) != Some(obj)` with `obj` a local leaks
  one object per call
  (`a-comparison-of-an-optional-with-some-of-a-local-leaks-one-object-when-the-callee-holds-a-vec`).
- Microchip's `canfdspi` driver could not be fetched; its rule on ECC and the
  RAM is taken from the reference manual's Example 3-2.
