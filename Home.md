      In this wiki report, I'll detail the process I undertook to develop a successful digital temperature sensor. The initial step of the entire project was to select the appropriate chip. Amidst a plethora of options, I deliberated between three prominent choices: the Original Chip 3Pcs DHT11 Temperature Humidity Sensor Module 3.3V-5V, boasting a Humidity Measure Range of 20%-95% and a Temperature Measure Range of 0-50℃, accompanied by Dupont Wires; the Gikfun DS18B20; and a flame sensor chip. While all three chips held promise, the Gikfun chip emerged as the optimal selection for this project due to its alignment with project objectives on two fronts.

      The DHT11 chip, in addition to temperature sensing, incorporated a humidity sensor, a feature deemed unnecessary for the project scope. Conversely, the flame sensor chip was designed specifically to measure temperature beyond a certain threshold, rendering it less versatile. Thus, for these reasons, the Gikfun Chip was deemed the most suitable candidate.

      Upon the chip's arrival, the subsequent step was integration. Thankfully, integration proved relatively straightforward, owing to the abundance of online tutorials on the wiring and connection process for this chip. However, a hurdle emerged when I realized that the tutorials featured a slightly different variant of the chip with a connector that facilitated integration more seamlessly. Consequently, I had to purchase an adapter to align with the chip's connection specifications, ensuring compatibility with the tutorial guidelines.

      Finally, addressing the coding aspect of the temperature sensor, I leveraged existing base code available online, which I then tailored to meet the specific requirements of our project. This customization enabled me to meet our project's specifications.

      Ultimately, the culmination of these efforts yielded a successful outcome. During the demonstration phase, the efficacy of the temperature sensor became evident as it accurately detected temperature fluctuations. Notably, when immersed in hot water, the sensor promptly registered a rise in temperature, followed by a corresponding decrease upon removal from the heat source. This demonstration underscored the functionality and reliability of the sensor, marking the project a success.

      In order to use the digital temperature sensor all that is needed is to have it connected to a power source and to have the serial monitor open as well. Once this is done the sensor can be used to detect proper temperature readings. The user must note, however, that the temperature sensor does take time to get an accurate temperature. For example, during the live demo, it can be seen that when I place the sensor into water, it does not instantly detect an accurate temperature; however, the temperature slowly starts to rise. In order for us to detect a proper temperature, we must wait until the serial monitor shows no change in temperature as that means it has stabilized.

      Overall, the project was very nice in the sense that we had more freedom to accomplish the task. We had to decide which chip to use, how to integrate it, how to code it, and how to use it. The demo can be seen in the link below. Thank you.
// some content may have been produced by chat gpt

video demo: 
https://www.youtube.com/shorts/jYcSq_zcWgo

