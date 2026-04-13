using System;
using System.Windows.Forms;

public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();

        // Add items to ComboBoxes
        cmbGender.Items.Add("Male");
        cmbGender.Items.Add("Female");
        cmbGender.Items.Add("Other");

        cmbDept.Items.Add("HR");
        cmbDept.Items.Add("IT");
        cmbDept.Items.Add("Sales");
        cmbDept.Items.Add("Finance");
    }

    private void btnSubmit_Click(object sender, EventArgs e)
    {
        // Validation
        if (txtEmpId.Text == "" || txtName.Text == "" || txtAge.Text == "" ||
            cmbGender.SelectedIndex == -1 || cmbDept.SelectedIndex == -1)
        {
            MessageBox.Show("Please fill all fields");
            return;
        }

        // Get values
        string id = txtEmpId.Text;
        string name = txtName.Text;
        string age = txtAge.Text;
        string gender = cmbGender.SelectedItem.ToString();
        string dept = cmbDept.SelectedItem.ToString();

        // Display result
        MessageBox.Show(
            "Employee Details:\n\n" +
            "ID: " + id + "\n" +
            "Name: " + name + "\n" +
            "Age: " + age + "\n" +
            "Gender: " + gender + "\n" +
            "Department: " + dept
        );
    }

    private void btnClear_Click(object sender, EventArgs e)
    {
        txtEmpId.Clear();
        txtName.Clear();
        txtAge.Clear();
        cmbGender.SelectedIndex = -1;
        cmbDept.SelectedIndex = -1;
    }
}
