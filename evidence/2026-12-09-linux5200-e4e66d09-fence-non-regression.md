# Linux #5200 native fence non-regression

GX-ROWS tested exact `e4e66d094fbf5c57e19814bff1c9cc60a147ffa3` using cloud-build `48148376268` (kernel SHA-256 prefix `af906a02616c`) and matching DTBs on J700 (T8140, G17P B1) and J616s (T6040, G16S B1). Both passed all 1,024 fence-merge cases and reported zero GPU faults, kernel errors, warnings, or failed units, with SELinux enforcing.

The J700 trial boot `1d21836a` restored to `3857c758`. The J616s trial boot `57d01873` restored to `e95e8d9e`. These rows cover non-regression on the two tested GPU families. Direct G18G bounded-VA validation on J873g remains separate. [Exact native receipt](https://github.com/aurora-silicon/linux/pull/5200#issuecomment-7534047784)
