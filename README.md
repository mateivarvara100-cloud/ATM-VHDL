# ATM Controller on FPGA (VHDL)

An ATM (cash machine) in VHDL for the Basys 3 board. The user picks an account, enters a PIN and can deposit, withdraw, check the balance or change the PIN, using the board's switches, buttons, LEDs and 7-segment display.

Built by Andrei Popa and Matei Varvara as a university project at the Technical University of Cluj-Napoca.

## Features

- Eight accounts, each with its own PIN and balance
- Card blocked after three wrong PINs
- Deposit, withdrawal, balance check and PIN change
- Withdrawals of up to 1000 EUR, with separate errors for insufficient funds, missing banknotes and going over the limit
- Banknote store with seven values (5 to 500 EUR) that chooses which notes to release
- Optional receipt for withdrawals

## Design

The project is split into a command unit and an execution unit:

- **Command unit:** a state machine with 13 states that decides which block is active.
- **Execution unit:** separate blocks for PIN check, deposit, withdrawal, cash release and PIN change, plus memories for PINs, balances and banknotes.

Amounts are stored in BCD, so each digit goes straight to the 7-segment display without conversion. The buttons are debounced.

## Controls

| Control | Board | Role |
|---|---|---|
| `CLK1` | center button | Confirm |
| `COUNT` | up button | Change the current digit |
| `CLK2` | right button | Move to the next digit |
| `UPDOWN` | SW0 | Count up (on) or down (off) |
| `RESET` | SW1 | Reset to standby |
| `clr` | SW2 | Turn the display off |
| `C` | SW12 to SW10 | Account number |
| `I` | SW14, SW13 | Select the operation |
| `InserareCard` | SW15 | Insert or remove the card |

## How to use it

1. Set the account number, turn on SW15 to insert the card and press `CLK1`.
2. Enter the four-digit PIN and press `CLK1`. For a first test, use account `000` with PIN `5861`.
3. Choose an operation with SW14 and SW13, then press `CLK1`:

   | SW14 | SW13 | Operation |
   |---|---|---|
   | 0 | 0 | Deposit |
   | 0 | 1 | Withdraw |
   | 1 | 0 | Check balance |
   | 1 | 1 | Change PIN |

4. Enter the amount or the new PIN if needed and confirm with `CLK1`. For a receipt, turn on SW14 before confirming a withdrawal.
5. Turn SW13 on for another operation, or off to finish, and press `CLK1`. To finish, turn off SW15 and press `CLK1` again.

The accounts and PINs are made-up test data. All of them are listed in the documentation.

## Running it

1. Open `ATM Bancar/ATM/project_test3/project_test3.xpr` in Vivado (made with version 2025.1, part `xc7a35tcpg236-1`).
2. Generate the bitstream and program the board. The top-level module is `Interface`.

## Documentation

The full documentation, in Romanian, is in [Documentatie.docx](ATM%20Bancar/Documentatie.docx).
