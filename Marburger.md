[<< Back to Home](https://github.com/VasilyevEvgeny/self-focusing/wiki/Home)

To verify the correctness of the implementation of the Kerr nonlinearity, tests related to self-focusing of Gaussian beams were implemented. There is a [Marburger formula](https://pdf.sciencedirectassets.com/271500/1-s2.0-S0079672700X00870/1-s2.0-0079672775900038/main.pdf?x-amz-security-token=AgoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJGMEQCIAmU6S2TA%2BiHKG4C88EUXyK1Vq4GN6XP0CKgH8jO6hR%2FAiAPqacXTfxM2aT9vOjFCdmZJmmrn9KSfHaeLbaIxsxV7SrjAwjs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAIaDDA1OTAwMzU0Njg2NSIMf5CC1Kmmwk8uG%2BXKKrcDN4ngnUEMRUU1F0vAYDSaJbBi81YWcunRy%2B3UekU5g6USx1thKQ3f%2FylJ07SWLpBiHk6xhpPytwQIFfASBfJTUHGpTLyJ3dzmYs8SY3ZXfB1wVjopyBTL8Q%2FBICRZTqfFN0JcUkL3hhznXYul3DjocjuvgnxYNBWNzwjUpO3rwtDy6%2FdfHnDrw0mSU8Zbk%2FrLWvgRfR3Qttmlcbjr9enBKh2uXvLCJpsBQWpB5XDHRrWkr1HyzpGJ0UJoamMg9GePP8uKAqXWIEDrq5HDNpuCN7S15n0%2BgZ3Xu0xsPEsVvWqk1TQGjSOWYSdasFyxqdnJKRv5qSe4sIjETA8ZMU19rVgIgR6D7oR8yUx%2Be4iFE0SmtvzcmbZurJGB0XItQZLkLBlxj1%2FjS1oPTeYI7X6bO%2F3AIYD%2FbIRtvQ9tehj9k8ICuHWgAjE2QiiXilipYszr6DwHk0M4M7VBhdT%2F0j109g%2BqSFdGyhWblO1Nx2zBCOwYjFIHt3eT03gnwXmjD0OQ49584e7S63a3f4HTP25suZG1Xnh%2BJV%2B00xtnwlrNwbQsjLBat0vhfWyvemvC07CmdV5W1lEtMzCdho7oBTq1Aejbcat9mYBj3zDN5PLLshkXXercd1mOynEf1vTiDWJRPGJ5uTxf7cLILgtnImkXnAjkUKXKNyTMuHHhLy1nXPh0fIRKzAGVrvEqWIUCqgFTWHdVEeFrNb5DIvjp6WXUDabjVXy2TgR8LR5hVq9OcyKeG1p5kTaAZo1%2FuegFASF6xBP%2FevBtaKC%2BNyThLzqaeaSEcZhomrqkhrUgZbmlAdp4CS8AgIVkqjQ3uqPoSIPFtwHme1o%3D&AWSAccessKeyId=ASIAQ3PHCVTY4L2BCMJG&Expires=1560514698&Signature=IOwJHQBH8uL%2FCCZJ9iHLJOooeZA%3D&hash=dad6d36caf9e0a134731842274c6524cf3529b763e970dbac544aae135b550d3&host=68042c943591013ac2b2430a89b270f6af2c76d8dfd086a07176afe7c76c2c61&pii=0079672775900038&tid=spdf-2c855eb3-b6c0-4e0a-8d6d-55ac127adde4&sid=98ae69c29ad2a74aa8883348780b77271880gxrqb&type=client), which describes the dependence of the self-focusing distance on the excess of the Gaussian beam above the critical power. According to this formula, the greater the excess of power over the critical, the faster the beam will self-focus. The function that calculates this distance in the program is:

```python
@staticmethod
def __marburger(p_rel):
    return 0.367 / sqrt((sqrt(p_rel) - 0.852)**2 - 0.0219)
```

The formula was tested for Gaussian beams in `BeamR` and `BeamXY` classes. Test results are presented in the following graph:

![example_marburger](https://github.com/VasilyevEvgeny/self-focusing/blob/master/resources/wiki/marburger/example_marburger.png) 
