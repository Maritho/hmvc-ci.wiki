Cara mengaktifkan Mode Contructions pada hmvc-ci

1. Ubah $config['maintenance_mode'] = FALSE; pada file application/config/config.php ke TRUE
2. Ubah $config['maintenance_ips'] = array('192.168.1.1', '123.123.123.123'); ke IP public anda.
3. Harusnya ini sudah berhasil