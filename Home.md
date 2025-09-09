# Rusty's "Smart" Heating Pad Project

I created an automated heating pad controller for Rusty, using a Raspberry Pi 5 and a Sunfounder 4-channel relay module. This project lets me control when Rusty's heating pad (located under his bed) turns on and off, keeping him cozy and comfortable, all through a bit of tech magic! 🐈‍⬛💻🔥

## Project Hardware and Control Overview 🛠️🔌

The smart heating pad project uses a Raspberry Pi connected to a relay board via GPIO pins. The control signal is wired to GPIO 14.

To integrate the relay, I cut the heating pad’s power cord (thankfully, I cut the correct wire! ✂️😅). This exposed the live and neutral wires:
- The **live wire** from the wall plug connects to the **COM (Common)** terminal on the relay.
- The **live wire** going to the heating pad connects to the **NO (Normally Open)** terminal.
- The **neutral wire** bypasses the relay and connects directly from the wall plug to the heating pad.

When the Raspberry Pi sends a signal to GPIO 14, it triggers the relay, which completes the circuit and powers the heating pad.

Currently, I use a simple Python script with a `while True` loop to switch the heating pad on for 10 minutes and off for 10 minutes. There are plans to develop a more advanced control program in the future.

<img width="400" height=auto alt="image" src="https://github.com/user-attachments/assets/241846d0-054c-4190-a722-63a4997059a2" />
<img width="400" height=auto alt="image" src="https://github.com/user-attachments/assets/61153efe-0318-4628-908f-77ae952efb75" />
<img width="400" height=auto alt="image" src="https://github.com/user-attachments/assets/f1d81c89-a79b-4ebe-878d-c10deb5162e9" />

## Why This Project Matters ❤️‍🩹🐱

Rusty was recently formally diagnosed with arthritis. While we knew this was inevitable since he is 13, imaging from a vet visit really showed the severity. With arthritic animals, it is extra important they have a warm and dry bed to sleep in. Rusty loves heat anyway, and the heating pad is extra soothing on his joints. With it being winter at the time, I was frustrated with the fact that heating pads all turn off automatically, and don't come back on (obviously it's a safety measure). With a maximum on time of two hours for the other heating pad we were using, I got to thinking "I wish there was a way that we could make it so that he could be toasty all night." This isn’t just about keeping Rusty warm—it's a great way to combine my interests in tech, automation, and problem-solving. Plus, it’s a small step into IoT projects, which I’m excited to explore more.

## Future Directions 🚀📈

I would like to write a more advanced script to control the heating pad.
I'm also thinking of adding temperature sensors or even a motion sensor! 🛠️✨