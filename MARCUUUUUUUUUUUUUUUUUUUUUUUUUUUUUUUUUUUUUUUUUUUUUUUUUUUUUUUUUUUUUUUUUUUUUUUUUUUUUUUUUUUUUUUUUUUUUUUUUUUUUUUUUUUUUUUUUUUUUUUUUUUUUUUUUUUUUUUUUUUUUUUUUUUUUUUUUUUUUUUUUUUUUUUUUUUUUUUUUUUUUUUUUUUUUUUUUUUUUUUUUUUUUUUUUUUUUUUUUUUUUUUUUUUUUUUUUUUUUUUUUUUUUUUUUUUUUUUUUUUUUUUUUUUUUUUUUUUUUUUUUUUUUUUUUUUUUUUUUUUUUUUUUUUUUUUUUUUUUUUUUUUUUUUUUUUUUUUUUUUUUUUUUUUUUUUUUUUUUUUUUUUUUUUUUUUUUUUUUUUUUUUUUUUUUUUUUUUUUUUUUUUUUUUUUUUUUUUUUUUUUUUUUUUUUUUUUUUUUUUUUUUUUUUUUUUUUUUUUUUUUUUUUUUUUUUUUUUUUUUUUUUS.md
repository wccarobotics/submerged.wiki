
![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)
![Screenshot_24-3-2025_10538_www canva com](https://github.com/user-attachments/assets/7a673e7d-2803-43a1-bff2-b00358d54f13)
![Screenshot_13-3-2025_104429_www canva com](https://github.com/user-attachments/assets/74742e0c-64d9-4c36-a929-b9d31dcb1c10)
![W Marcus 2](https://github.com/user-attachments/assets/a7d6e716-b09a-4d2b-b4e7-1cf52717b644)
![W  Marcus](https://github.com/user-attachments/assets/20a786dd-cabe-48db-a7f6-fcdd83750faf)
![Screenshot_24-3-2025_10538_www canva com](https://github.com/user-attachments/assets/c99b7724-a53f-409f-ade1-c45bd282271e)
![Screenshot_13-3-2025_104429_www canva com](https://github.com/user-attachments/assets/a737d3f9-ee15-4d80-8b29-4b6ed6b4670c)
![Screenshot_24-3-2025_10538_www canva com](https://github.com/user-attachments/assets/39613ee8-2233-4e55-9826-111464b89f1c)
![Screenshot_13-3-2025_104429_www canva com](https://github.com/user-attachments/assets/b09d13a0-6385-42ed-9f09-58e0854bafd9)
![W Marcus 2](https://github.com/user-attachments/assets/6397285b-37f6-49e3-b9ae-a95b2f3a2b5c)
![W  Marcus](https://github.com/user-attachments/assets/7960c4fe-fe58-415a-8a5b-d53e6016fbb6)
![Screenshot_24-3-2025_10538_www canva com](https://github.com/user-attachments/assets/eb48e9a5-eeb9-41e3-a7c5-f570f5a7a5f0)
![Screenshot_13-3-2025_104429_www canva com](https://github.com/user-attachments/assets/6500d26c-43cd-4263-8b11-b1ae65d28d3b)
![W Marcus 2](https://github.com/user-attachments/assets/42ee6c1d-de7b-4415-af6d-a558a2d2a205)
![W  Marcus](https://github.com/user-attachments/assets/db88e604-6ea2-4793-891a-a1d5128ee90e)
![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)vvvvvv![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)![OIP](https://github.com/user-attachments/assets/f36b16d9-8087-44c9-b790-db12f673964f)v
from base_robot import *
from pybricks.tools import Matrix
import images


def Run(br: BaseRobot):
    br.hub.display.animate([images.STAR, images.STAR_2], 200)
    br.hub.light.animate(
        (Color.RED, Color.YELLOW, Color.GREEN, Color.CYAN), 200
    )
    br.hub.speaker.play_notes(
        [
            "G4/4",
            "G4/4",
            "E4/8",
            "G4/4",
            "E4/8",
            "G4/8",
            "E4/8",
            "D4/8",
            "G4/4",
            "R/8",
            "R/8",
            "G4/8",
            "D5/8",
            "E5/8",
            "D5/8",
            "E5/8",
            "D5/4",
            "C5/16",
            "B4/16",
            "A4/8",
            "G3/4",
            "A3/4",
            "G3/4",
            "G5/4",
        ],
        160,
    )
    while not Button.CENTER in br.hub.buttons.pressed():
        br.hub.light.on(Color.MAGENTA)


# Don't modify the code below
# It runs the Run method if this file is run directly (not from the master program)
if __name__ == "__main__":
    br = BaseRobot()
    Run(br)


