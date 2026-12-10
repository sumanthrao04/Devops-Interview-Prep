An **IPv4 (Internet Protocol version 4)** address is a 32-bit number that uniquely identifies a device on a network. It is divided into **4 octets** (bytes) of 8 bits each, written in dotted-decimal notation where each octet ranges from `0` to `255`

Every IPv4 address is split into two parts:

* **Network ID:** Identifies the specific network.
* **Host ID:** Identifies an individual device within that network.

## IPv4 Address Classes

Classful addressing divides the IPv4 space into five classes (**A through E**) based on the value of the first octet. Classes A, B, and C determine how many bytes belong to the Network ID versus the Host ID.

| Class | First Octet Range | Leading Bits | Default Subnet Mask (CIDR) | Net / Host Bits | Purpose |
| --- | --- | --- | --- | --- | --- |
| **A** | `1` – `126` | `0` | `255.0.0.0` (`/8`) | 8 / 24 | Very large networks |
| **B** | `128` – `191` | `10` | `255.255.0.0` (`/16`) | 16 / 16 | Medium-to-large networks |
| **C** | `192` – `223` | `110` | `255.255.255.0` (`/24`) | 24 / 8 | Small networks (home/office) |
| **D** | `224` – `239` | `1110` | N/A | N/A | Multicast |
| **E** | `240` – `255` | `1111` | N/A | N/A | Experimental / Reserved |

> **Note:** `127.0.0.0` – `127.255.255.255` is reserved for **loopback** testing (such as `127.0.0.1` for localhost), and `0.0.0.0` is reserved for default routing.

---

## How to Calculate IPv4 Values

Given any Class A, B, or C IPv4 address, follow these five steps:

1. **Identify the Class:** Look only at the **first octet** and match it to the range in the table above. This tells you the default subnet mask and how many octets belong to the Network ID vs. Host ID.
2. **Find the Network ID:** Keep the Network octets unchanged and set all Host octets to `0`.
3. **Find the Broadcast Address:** Keep the Network octets unchanged and set all Host octets to `255`.
4. **Find the Usable Host Range:**
* **First usable IP:** Network ID + 1 (in the last octet)
* **Last usable IP:** Broadcast Address - 1 (in the last octet)


5. **Calculate Total Usable Hosts:** Use the formula:

$$\text{Usable Hosts} = 2^h - 2$$



where $h$ is the number of host bits. You subtract `2` because the Network ID and Broadcast Address cannot be assigned to devices.

---

## Worked Example: `172.16.25.40`

1. **Class:** The first octet is `172`, which falls between `128` and `191` $\rightarrow$ **Class B**.
2. **Default Subnet Mask:** `255.255.0.0` (`/16`), meaning the first 2 octets (`172.16`) are the Network ID and the last 2 octets (`25.40`) are the Host ID.
3. **Network ID:** `172.16.0.0`
4. **Broadcast Address:** `172.16.255.255`
5. **Usable Host Range:** `172.16.0.1` to `172.16.255.254`
6. **Total Usable Hosts:** Class B has $h = 16$ host bits:

$$2^{16} - 2 = 65,536 - 2 = 65,534 \text{ usable hosts}$$


## How to calculate Octet Range of each classes
Every IPv4 class range comes directly from **binary-to-decimal conversion** of the first octet (8 bits).

Each of the 8 bit positions has a fixed decimal value (powers of 2 from left to right):

| Bit Position | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Power of 2** | $2^7$ | $2^6$ | $2^5$ | $2^4$ | $2^3$ | $2^2$ | $2^1$ | $2^0$ |
| **Decimal Value** | **128** | **64** | **32** | **16** | **8** | **4** | **2** | **1** |

To identify which class an IP belongs to, the designers of IPv4 locked a specific pattern of **leading bits** (starting from the left) for each class:

* **Minimum value:** Keep the locked leading bits, and set all remaining bits to `0`.
* **Maximum value:** Keep the locked leading bits, and set all remaining bits to `1`.

---

## Exact Calculation for Each Class

### Class A (Leading bit: `0`)

The first bit is locked to `0`. The remaining 7 bits can be anything from all `0`s to all `1`s.

* **Minimum:** `0` `0000000` $= 0$
* **Maximum:** `0` `1111111` $= 64 + 32 + 16 + 8 + 4 + 2 + 1 = 127$
* **Why `1` to `126`?** The theoretical range is `0` to `127`, but `0` (`0.0.0.0`) is reserved for default routing and `127` (`127.x.x.x`) is reserved for loopback testing. Removing those two leaves **`1` – `126**`.

### Class B (Leading bits: `10`)

The first two bits are locked to `10` (meaning `128` is ON, `64` is OFF).

* **Minimum:** `10` `000000` $= 128$
* **Maximum:** `10` `111111` $= 128 + 32 + 16 + 8 + 4 + 2 + 1 = 191$
* **Range:** **`128` – `191**`

### Class C (Leading bits: `110`)

*(Quick note: Class C starts at **192**, not 182.)*
The first three bits are locked to `110` (`128` and `64` are ON, `32` is OFF).

* **Minimum:** `110` `00000` $= 128 + 64 = 192$
* **Maximum:** `110` `11111` $= 128 + 64 + 16 + 8 + 4 + 2 + 1 = 223$
* **Range:** **`192` – `223**`

### Class D (Leading bits: `1110`)

The first four bits are locked to `1110` (`128`, `64`, and `32` are ON, `16` is OFF).

* **Minimum:** `1110` `0000` $= 128 + 64 + 32 = 224$
* **Maximum:** `1110` `1111` $= 128 + 64 + 32 + 8 + 4 + 2 + 1 = 239$
* **Range:** **`224` – `239**`

### Class E (Leading bits: `1111`)

The first four bits are locked to `1111` (`128`, `64`, `32`, and `16` are all ON).

* **Minimum:** `1111` `0000` $= 128 + 64 + 32 + 16 = 240$
* **Maximum:** `1111` `1111` $= 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255$
* **Range:** **`240` – `255**`

---

## Quick Memory Trick

Notice how each new class starts by adding the next power of 2 to the previous starting number:

* **Class A** starts at `0`
* **Class B** starts at `0 + 128` = **`128`**
* **Class C** starts at `128 + 64` = **`192`**
* **Class D** starts at `192 + 32` = **`224`**
* **Class E** starts at `224 + 16` = **`240`**

Each class ends at `1` less than where the next class begins.


## Examples to find the IP Address

Here are 3 IPv4 addresses (in mixed order so you can practice identifying the class first):

1. **`201.45.18.77`**
2. **`104.22.150.9`**
3. **`156.88.14.210`**

For each IP address, calculate the following:

* **Class**
* **Default Subnet Mask** (and CIDR notation)
* **Network ID**
* **Broadcast Address**
* **Usable Host Range** (First usable IP – Last usable IP)
* **Total Usable Hosts**

Take your time and reply with your answers—I'll check them step by step once you're ready.

### 1. `201.45.18.77`

* **Class:** **Class C** (first octet `201` is in `192`–`223`)
* **Default Subnet Mask:** `255.255.255.0` (`/24`)
* **Network ID:** `201.45.18.0`
* **Broadcast Address:** `201.45.18.255`
* **Usable Host Range:** `201.45.18.1` – `201.45.18.254`
* **Total Usable Hosts:** $2^8 - 2 = 256 - 2 = \mathbf{254}$

---

### 2. `104.22.150.9`

* **Class:** **Class A** (first octet `104` is in `1`–`126`)
* **Default Subnet Mask:** `255.0.0.0` (`/8`)
* **Network ID:** `104.0.0.0`
* **Broadcast Address:** `104.255.255.255`
* **Usable Host Range:** `104.0.0.1` – `104.255.255.254`
* **Total Usable Hosts:** $2^{24} - 2 = 16,777,216 - 2 = \mathbf{16,777,214}$

---

### 3. `156.88.14.210`

* **Class:** **Class B** (first octet `156` is in `128`–`191`)
* **Default Subnet Mask:** `255.255.0.0` (`/16`)
* **Network ID:** `156.88.0.0`
* **Broadcast Address:** `156.88.255.255`
* **Usable Host Range:** `156.88.0.1` – `156.88.255.254`
* **Total Usable Hosts:** $2^{16} - 2 = 65,536 - 2 = \mathbf{65,534}$


## Understanding of NetworkID and HostID

Think of an IPv4 address like a **street address** for an apartment building:

* **Network ID** = The **building name/street** (shared by everyone living there).
* **Host ID** = The **flat/apartment number** (unique to each individual home).

The **Subnet Mask** is what draws the dividing line between the two parts.

---

## Real-World Example: A Home Wi-Fi Network

Suppose your home router uses the Class C network **`192.168.1.0`** with subnet mask **`255.255.255.0`** (`/24`).

* The first 3 octets (**`192.168.1`**) are the **Network ID** — identical for every device on your Wi-Fi.
* The last octet is the **Host ID** — unique for each device.

| Device | Full IPv4 Address | Network ID (Same) | Host ID (Unique) |
| --- | --- | --- | --- |
| **Wi-Fi Router** | `192.168.1.1` | `192.168.1` | `.1` |
| **Your Laptop** | `192.168.1.10` | `192.168.1` | `.10` |
| **Your Phone** | `192.168.1.25` | `192.168.1` | `.25` |
| **Smart TV** | `192.168.1.50` | `192.168.1` | `.50` |

---

## Why This Split Matters

* **Same Network ID** (e.g., `192.168.1.10` and `192.168.1.25`): Your laptop and phone know they are on the **same local network** and can communicate directly.
* **Different Network ID** (e.g., `192.168.1.10` vs. `192.168.2.10`): Even though only one digit changed, `192.168.2` is a **completely different network**. Your laptop must send the data to a **router** to reach it.
* **Two Reserved Host IDs:** You cannot assign Host ID `.0` (it represents the whole network: `192.168.1.0`) or `.255` (the broadcast address that sends a message to every device on the network: `192.168.1.255`).