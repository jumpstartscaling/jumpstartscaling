# Subsystem traces  /  jumpstartscaling

## Initialize storage at startup

The application awaits database initialization inside the registered FastAPI lifespan function.

[Source at line 22](https://github.com/jumpstartscaling/jumpstartscaling/blob/66286597ae5e7530dc72b26961db1de8b2f807f4/python-api/app/main.py#L22-L22) · [Machine evidence](https://github.com/jumpstartscaling/jumpstartscaling/blob/66286597ae5e7530dc72b26961db1de8b2f807f4/python-api/app/main.py#L19) · [Explanation basis](https://github.com/jumpstartscaling/jumpstartscaling/blob/66286597ae5e7530dc72b26961db1de8b2f807f4/python-api/app/main.py#L44)

The app constructor binds the async lifespan callback.

The source establishes a candidate operation. Its running consumer and revision have not been verified.

