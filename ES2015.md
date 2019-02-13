## Class

```class Character {
  constructor(speed) {
    this.speed = speed
  }

  move(xPos, yPos) {
    this.xPos = xPos + speed
    this.yPos = yPos + speed
  }

  get position() {
    return { this.xPos, this.yPos}
  }
}
```