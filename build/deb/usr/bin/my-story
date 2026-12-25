#!/usr/bin/env python3

import os
from datetime import datetime


def make_story(name: str) -> str:
    return (
        f"One day, {name} decided to explore the world of Linux. "
        "With curiosity and a little courage, they started learning "
        "how computers work. Every command taught them something new. "
        f"By the end of the day, {name} had created their very first "
        "Linux application. The adventure had just begun!"
    )


def show_system_info() -> None:
    now = datetime.now().astimezone()

    print("\n--- Basic system information ---")
    print(f"Local time: {now:%Y-%m-%d %H:%M:%S %Z}")
    print(f"OS family: {os.name}")
    print(f"Home directory: {os.path.expanduser('~')}")
    print(f"Current directory: {os.getcwd()}")
    print(f"CPU cores available: {os.cpu_count() or 'Unknown'}")

    # os.uname() is available on Linux and other Unix-like systems.
    if hasattr(os, "uname"):
        system = os.uname()
        print(f"Kernel: {system.sysname} {system.release}")
        print(f"Machine architecture: {system.machine}")


def main() -> None:
    name = input("Enter your name: ").strip()

    if not name:
        print("Please enter a name and try again.")
        return

    print(f"\nHello, {name}!")
    print("\n--- Your story ---")
    print(make_story(name))
    show_system_info()


if __name__ == "__main__":
    main()