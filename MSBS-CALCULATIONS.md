MSBS Initialization:
Actuator Selection
Total mass of the machine = 0.673782 kg

Force = M × a
Force = 0.673782 × 9.81
Force = 6.60980142 N

Torque = Force × radius
Torque = 6.609 × 0.0065
Torque = 0.43805 kg-cm

By considering Factor of Safety of 1.5:
Tmax = T × 1.5
Tmax = 0.43805 × 1.5
Tmax = 0.657 kg-cm

➡️ We are using 2 DC MOTORS so:
0.657 / 2 = 0.3285 kg-cm

By calculation we should use 150 rpm. But our prototype requires delayed motion, hence by considering motion and torque, we are using 30 rpm DC actuator.

Adaptor Selection:
Full load current of DC motor = 300 mA

We are using 2 motors, so 2 × 300 = 600 mA = 0.6 A

By considering electrical safety factor 1.2:
Current required = 0.6 A × 1.2 = 0.72 A

So considering next higher value, we need to use an adaptor at rated voltage of 12V

➡️ 12V adaptor is required.