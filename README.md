const words = "я тебя люблю"
const heart = fill(words)
const fir = grow(heart)
for (const branch of fir) {
  await branch.unfold()
}
const light = fir.glow()
light.spiralTo(fir.top)
await heart.pause()
heart.shine()
return heart.wish()
