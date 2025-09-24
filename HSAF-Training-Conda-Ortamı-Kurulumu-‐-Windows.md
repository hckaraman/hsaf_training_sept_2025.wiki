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
REM Create new environment
conda create -y -n hsaf_training -c conda-forge python=3.10

REM Install GIS / Remote sensing packages
conda run -n hsaf_training conda install -y -c conda-forge gdal rasterio shapely ipyleaflet geopandas

REM Install core scientific stack
conda run -n hsaf_training conda install -y -c conda-forge numpy pandas matplotlib xarray netcdf4 cfgrib rioxarray

REM Install Jupyter environment
conda run -n hsaf_training conda install -y -c conda-forge jupyterlab notebook

REM Install visualization tools
conda run -n hsaf_training conda install -y -c conda-forge bokeh ipywidgets

REM Install utilities
conda run -n hsaf_training conda install -y -c conda-forge tqdm pip

echo.
echo Installation completed! Activate later with:
echo   conda activate hsaf_training
pause
