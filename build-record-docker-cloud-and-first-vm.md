# Build Record — Docker, My Own Cloud, and My First Virtual Machine

**By Ken Blum** — filed December 11, 2026, in the my-layer-defense-concept repository
**Purpose:** Evidence for Layers 4, 5, and 3 of the layered design. Dated, checkable, and written the way it happened — including the fights.

A note on words, because this record does not stretch the truth: I did not write the Docker software. What I did — at my own keyboard, on my own machine — is **install and configure Docker, prove it, write and validate a Docker Compose blueprint, and build my own working home cloud on top of it.** That is the claim, and the evidence below backs exactly that claim.

---

## Part 1 — Docker (installed and proven, November 20, 2026)

- **Machine:** ASUS Chromebook, Linux environment (Debian 13).
- Docker was installed from the terminal over Nov 18–20, 2026 — a multi-evening fight with long commands, solved by a copy-paste method developed during the install (commands pasted from the chat on the same device, verified by photo before Enter; that method is still my standard for terminal work).
- **Proof:** the `hello-world` container ran successfully on **November 20, 2026** — Docker's own confirmation that the engine works. The hello-world container (`mystifying_hugle`, exited code 0 — finished successfully, by design) is still visible in the container list photo in Part 2.
- Docker Compose **v5.8.0** confirmed during the cloud build; my user added to the docker group so containers run without sudo.

## Part 2 — My own cloud (built November 22, 2026; move-in closed November 23)

On the evening of **November 22, 2026**, I built my own home cloud on that Docker install:

- **The blueprint:** a Docker Compose file defining one stack, `cloud`, with two services and named volumes for the data. The blueprint as saved before the build is filed with this record: [`evidence/docker-compose-cloud-2026-11-22.yml`](evidence/docker-compose-cloud-2026-11-22.yml). (The running file on the Chromebook later gained one temporary Portainer setup fix during the build — see the fight below.)
- **Portainer CE 2.45.4** — the container dashboard. Admin account created by me.
- **Nextcloud 35.0.3** — the cloud itself. Admin account created by me; SQLite database, chosen deliberately to fit the machine's RAM.
- **Proof it ran:** Portainer's container list that night showed **nextcloud — running** and **portainer — running** in the `cloud` stack. Photo (lightly redacted — account name and internal container addresses blurred, per this repo's rule of publishing the pattern, never the instance): [`evidence/portainer-containers-2026-11-22.jpg`](evidence/portainer-containers-2026-11-22.jpg).
- **The fight, kept in the record:** Portainer's first-admin setup hung four times. The cause, found from the logs: Portainer mints a new setup token at every start, and the form kept submitting the *first* start's token. The fix was a one-line change to the blueprint (`--no-setup-token`) and a recreate — admin creation succeeded immediately after. Diagnosis by evidence, not by guessing.
- **Recovery proven:** after a full Chromebook restart, both containers came back up on their own in seconds (`restart: unless-stopped`, data in named volumes) — the cloud recovered exactly as designed.
- **Reaching it from my phone:** the home Wi-Fi blocked device-to-device traffic (client isolation), proven by splitting the chain hop by hop. The answer was **Tailscale**: installed that night, and the cloud got a private tailnet address. By 11:00 PM I confirmed full access from my phone.
- **Move-in closed November 23, 2026:** the Nextcloud app on my phone logged in, and **three files uploaded from the phone landed in the cloud's Files** — the upload pipe proven end to end. All passwords in this build were typed by me and are recorded nowhere.

## Part 3 — My first virtual machine, kenvm (built November 23, 2026)

The next evening I built my first virtual machine, end to end, in one sitting:

- Grew the Chromebook's Linux disk from **10 GB to 30 GB** to make room.
- Installed **QEMU**; verified `/dev/kvm` present — hardware acceleration available and used.
- Downloaded the **Alpine Linux 3.24.4** virt ISO (67 MB — sized for the machine's real limits) and created an **8 GB qcow2** disk.
- Booted the VM to the Alpine login prompt, then ran the installer — including recovering, one prompt at a time, from an installer question-order detour that had scattered my answers into the wrong fields. Nothing was installed wrongly; the install was restarted cleanly and finished.
- **Proof:** the installer photo filed with this record shows **"Installation is complete"** at the `kenvm:~#` prompt: [`evidence/kenvm-install-complete-2026-11-23.jpg`](evidence/kenvm-install-complete-2026-11-23.jpg).
- Final step: powered off, relaunched **from the disk alone** (no ISO), and logged in as root on the installed system. **kenvm boots independently.**
- **Spec:** QEMU/KVM · Alpine Linux 3.24 · 512 MB RAM · 1 CPU · 8 GB qcow2 · hostname `kenvm`.

## What this record is for

These three builds are the foundation layers of my security design — containers (Layer 4), my own cloud (Layer 5), and virtual machines (Layer 3). They are also the first entries in my evidence stack: dated, photographed, and written down with the failures left in.

**Next entry, planned tonight (December 11, 2026):** install **tshark** (Wireshark's terminal form, sized for kenvm) inside the VM — the first brick of Layer 10, the watching layer — and document it here the same way.

---

*Every step above was done at my own keyboard, on my own machine, in my own lab. Passwords and keys were mine alone and appear nowhere in this record. — Ken Blum*
