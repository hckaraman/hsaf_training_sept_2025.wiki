# HSAF Training Conda Ortamı Kurulumu

Bazı kullanıcılar `environment.yml` dosyası ile kurulum yaparken **"Solving Environment"** aşamasında uzun süre bekleme sorunu yaşayabiliyor.  
Bu sorunu aşmak için paketleri tek tek yükleyecek şekilde hazırlanmış bir Windows **batch** dosyası (`conda_install.bat`) paylaşıyoruz.  

Bu yöntem ile ortam daha hızlı ve sorunsuz kurulabilir.  

---

## Adımlar

1. [Miniconda](https://docs.conda.io/en/latest/miniconda.html) veya [Anaconda](https://www.anaconda.com/download) bilgisayarınıza kurulu olmalıdır.  
2. Aşağıdaki içeriği `conda_install.bat` adıyla kaydedin:  

3. Bu dosyayı mutlaka Anaconda Prompt içinde çalıştırın.
(Windows Komut İstemi veya PowerShell yerine Anaconda Prompt kullanmanız gerekir.)

4. Kurulum tamamlandığında ortamı şu şekilde aktifleştirebilirsiniz:

`conda activate hsaf_training`


```bat
@echo off
REM ===========================
REM Conda environment installer
REM ===========================

REM Create environment (only conda-forge channel)
conda create -y -n hsaf_training -c conda-forge python=3.10

REM Install core scientific stack
call conda install -y -n hsaf_training -c conda-forge ^
    numpy pandas matplotlib xarray netcdf4 cfgrib rioxarray h5py

REM Install GIS / Remote sensing packages
call conda install -y -n hsaf_training -c conda-forge ^
    rasterio gdal shapely ipyleaflet geopandas

REM Install visualization tools
call conda install -y -n hsaf_training -c conda-forge ^
    bokeh ipywidgets

REM Install Jupyter environment
call conda install -y -n hsaf_training -c conda-forge ^
    jupyterlab notebook

REM Install utilities
call conda install -y -n hsaf_training -c conda-forge ^
    tqdm pip

echo.
echo ======================================
echo Installation completed successfully!
echo To activate the environment, run:
echo   conda activate hsaf_training
echo.
echo If 'conda activate' does not work,
echo please run 'conda init' once, close
echo and reopen the terminal.
echo ======================================
pause
