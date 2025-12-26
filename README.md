# Distributed ETL: Dask vs Pandas

A comprehensive performance comparison and practical demonstration of using Apache Dask for distributed ETL (Extract, Transform, Load) operations on large datasets versus traditional Pandas-based approaches.

## Overview

This project showcases how Dask's distributed computing capabilities can handle large datasets (4GB+) efficiently by parallelizing operations across multiple workers, compared to the single-threaded limitations of Pandas.

## Key Features

- **Dataset Generation**: Programmatically generates a 4GB CSV dataset with realistic e-commerce data
- **Pandas ETL Pipeline**: Traditional single-core approach that demonstrates memory constraints
- **Dask Distributed ETL**: Parallel processing using Dask with 4 workers and 4 threads per worker
- **Performance Visualization**: Direct comparison of execution times between both approaches
- **Dask Dashboard**: Real-time monitoring of parallel task execution

## Dataset Schema

The generated dataset contains:
- `id`: Unique identifier
- `category`: Product category (Electronics, Clothing, Toys, Home, Groceries)
- `price`: Product price (10.0 - 500.0)
- `quantity`: Quantity purchased (1-10)
- `timestamp`: Transaction timestamp

## Setup

### Prerequisites

- Python 3.8+
- 8GB+ RAM (recommended for 4GB dataset processing)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Papince2059/Distributed-ETL-Dask-vs-Pandas.git
cd Distributed-ETL-Dask-vs-Pandas
```

2. Create a virtual environment:
```bash
python -m venv dask_env
dask_env\Scripts\activate  # On Windows
source dask_env/bin/activate  # On macOS/Linux
```

3. Install dependencies:
```bash
pip install -r requirement.txt
```

## Usage

Run the Jupyter notebook to execute the ETL pipeline:

```bash
jupyter notebook lates_2.ipynb
```

The notebook will:
1. Initialize a Dask client with 4 workers
2. Generate the 4GB dataset
3. Run the Pandas ETL pipeline
4. Run the Dask distributed ETL pipeline
5. Display performance comparison

## Results

The notebook generates a performance visualization comparing:
- **Pandas**: Single-core execution (baseline)
- **Dask**: Distributed execution across 4 workers

Typical results show Dask completing the operation **3-5x faster** than Pandas on 4GB datasets.

## File Structure

```
├── lates_2.ipynb              # Main Jupyter notebook with full ETL pipeline
├── requirement.txt            # Python dependencies
├── large_dataset.csv          # Generated 4GB dataset (created at runtime)
├── pandas_etl_results.parquet # Pandas output (created at runtime)
├── dask_etl_results.parquet   # Dask output (created at runtime)
└── README.md                  # This file
```

## Dependencies

See `requirement.txt` for the complete list. Key packages:
- `dask`: Distributed computing framework
- `pandas`: Data manipulation
- `numpy`: Numerical computing
- `jupyter`: Interactive notebooks
- `matplotlib`: Visualization

## Performance Notes

- Memory limit per Dask worker: 2GB
- Default workers: 4 with 4 threads each
- Dataset size: 4GB (customizable)

## License

MIT

## Author

[Your Name]

## References

- [Apache Dask Documentation](https://docs.dask.org/)
- [Dask Distributed](https://distributed.dask.org/)
