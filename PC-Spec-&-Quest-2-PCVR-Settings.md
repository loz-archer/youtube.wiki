![quest2_4090_7950x3d](https://github.com/user-attachments/assets/9056e0b7-86db-4945-bc9a-1c096cdd374e)

Last Updated: 7th August 2025

# Spec

- AMD Ryzen 9 7950X3D
- MSI GeForce Suprim Liquid X 4090
- Kingston HyperX Fury 32GB 6000 RAM
- Meta Quest 2 

## Quest 2

Resolution: 5408 x 2752 x 72hz
Powered Link Cable: https://www.amazon.co.uk/dp/B0BRQHN5MY

I run nearly all my VR games via SteamVR where possible. SteamVR acts as a broker between the Quest and the game rather than directly from the game into the Quest OpenXR runtime. It provides a fallback so should my headset be turned off or disconnects, I can more-often-than-not, reconnect the headset and carry on where I left off without the need to restart the game. This is ideal should the headset need to be turned off during endurance races to save power and recharge when I'm not in the car. 

## Disable "Asynchronous Spacewarp (ASW)"

I don't know about you but I hate ASW. This will disable it without having to worry about changing settings in Oculus Debug Tool or other things that get reset. I've been using it for a few months without any issue.

Using **regedit**:   
- Go to: `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Oculus`.
- Create a new `DWORD` with a name of: `AswDisabled`
- Give it a value of `1`.

<img width="986" height="668" alt="Screenshot registry with AswDisabled applied" src="https://github.com/user-attachments/assets/579e942c-5294-4f31-8537-e84347d49c0c" />

