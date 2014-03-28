<!DOCTYPE html>
<html>
<body>
<b>2014 3 28, 15:56:18</br>
Commit: 5d05da0dfdb80fcd05919daad6a637f0bd004a3 on report-pag</br></b>
<table border="1" style="(quote width:300px)">
<tr><td>Test Name</td><td>Error Improvement</td><td>Crashed?</td>
</tr><tr><td>Reducing (a+1)^2 - 1</td><td>0.04967709885742673</td><td>#f</td>
</tr><tr><td>Canceling after reassociation and commutation</td><td>+inf.0</td><td>#f</td>
</tr><tr><td>Canceling after reassociation</td><td>0.0657030223390276</td><td>#f</td>
</tr><tr><td>Test Kahan's classic (exp(x) - 1) / x</td><td>0.4032258064516129</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example in section 3.11</td><td>0.05938242280285035</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.3.7, e^x - 2 + e^-x</td><td>1.2658227848101267</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.3.6, ln(N + 1) - ln(N)</td><td>25.0</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.3.4, ³√(x + 1) - ³√x</td><td>-6.25</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.3.3, 1/(x + 1) - 2/x + 1/(x - 1)</td><td>-25.0</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.3.1, 1/(x + 1) - 1/x</td><td>0.19569471624266144</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.6, 1/√(x + 1) - 1/√x</td><td>0.1926782273603083</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.5, atan(N + 1) - atan(N)</td><td>-16.666666666666668</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.4, (1 - cos(x)) / sin(x)</td><td>+inf.0</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.2, sin(x) / x</td><td>+inf.0</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.1, √(x+1) - √x</td><td>0.049164208456243856</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.4.5, (x - sin(x)) / (x - tan(x))</td><td>3.7037037037037037</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.4.4, √(e^2x - 1 / e^x - 1)</td><td>0.041736227045075125</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.4.3, log(1 - x / 1 + x)</td><td>20.0</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) problem 3.4.1, (1 - (cos x)) / x^2</td><td>1.0416666666666667</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.10, ln(1 - x)/ln(1+x)</td><td>0.4048582995951417</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.9, 1/x - ctn(x)</td><td>50.0</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.8, (N+1) ln(N+1) - N ln(N) - 1</td><td>14.285714285714286</td><td>#f</td>
</tr><tr><td>Hamming (NMSE) example 3.7, e^x - x</td><td>-5.882352941176471</td><td>#f</td>
</tr><tr><td>/lib/function/arithmetic/cube.js math.cube for real arguments</td><td>+inf.0</td><td>#f</td>
</tr><tr><td>Code from GNU Octave 3.8, lo-specfun.cc, expm1</td><td>N/A</td><td>#t</td>
</tr><tr><td>Test from Benchmark.scala from Rosa</td><td>33.333333333333336</td><td>#f</td>
</tr></table>
</body>
</html>