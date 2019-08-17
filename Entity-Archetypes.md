**Player**

| Component         | Initial Values                                            | Notes              |
|-------------------|-----------------------------------------------------------|--------------------|
| Translation       | - Position = (0,0)                                        |                    |
| RenderMesh        | - Mesh = Quad - Material = TBD                            |                    |
| LocalToWorld      |                                                           | Used by RenderMesh |
| MovementComponent | - Acceleration = (0,0)<br>- Velocity = (0,0)<br>- MaxSpeed = 10 |                    |
| InputComponent    | - Enabled = true                                          |                    |
| FrictionComponent | - value = 0.98                                            |                    |