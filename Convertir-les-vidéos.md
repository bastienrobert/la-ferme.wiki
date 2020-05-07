## Export

Les vidéos doivent être exportées dans deux formats:
- mov (HEVC) pour iOS
- webm pour android

## Commandes

Export after effect vers webm:
```
ffmpeg -i coupdeboule\ 2.mov -c:v libvpx-vp9 -pix_fmt yuva420p out.webm
```

Export webm vers HEVC:


