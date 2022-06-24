### Langkah Ketiga : Membuat Class Dengan Nama "Koneksi".
1. Setelah membuat/menambahkan database, membuat tabel dan menambahkan kolom, langkah selanjutnya yaitu menghubungkan database yang nantinya dihubungkan dengan aplikasi. Namun sebelum membuat kelas, hal pertama yaitu membuat source package nya dengan memberi nama "aplikasirandompicker".


2. Setelah membuat kelas dengan nama "Koneksi", selanjutnya menambahkan source code berikut ini :.

`````````/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Class.java to edit this template
 */
package aplikasirandompicker;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JOptionPane;
/**
 *
 * @author USER
 */
public class Koneksi {
    
    private Connection connect;
    
    private String driverName = "com.mysql.jdbc.Driver";
    private String url = "jdbc:mysql://localhost:3306/data_mahasiswa";
    private String username = "root";
    private String password = "";
    
    public Connection getKoneksi(){
        
        if (connect == null){
            try {
                Class.forName(driverName);
                System.out.println("Class driver ditemukan");
                
                connect = DriverManager.getConnection(url, username, password);
            } catch (ClassNotFoundException | SQLException ex) {
                Logger.getLogger(Koneksi.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
        
        return connect;
    }
}
`````````



