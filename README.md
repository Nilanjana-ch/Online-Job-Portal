//# Online-Job-Portal
//An web application using java swing framework .... it is basically a portal where student , teacher and professionals can find job and match there skill...


private BackgroundPanel welcomeBackgroundPanel;   
private BackgroundPanel mainBackgroundPanel;      

private JPanel welcomePanel;
private JPanel loginPanel;
private JPanel registerPanel;
private JPanel roleSelectionPanel;
private Employer employerPanel;  
private AdminPanel adminPanel;           
private JobSeekerPanel jobSeekerPanel; 

private HashMap<String, String> userDatabase = new HashMap<>();

public HomePage() {
    // Initialize shared applications list 
    sharedApplications = new ArrayList<>();
    
    setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    setSize(800, 600);
    setExtendedState(JFrame.MAXIMIZED_BOTH);
    setLocationRelativeTo(null);
    setTitle("JobQuest - Online Job Portal");

    // Set icon
    try {
        Image icon = ImageIO.read(new File("C:\\Users\\sanji\\Downloads\\icon.png"));
        setIconImage(icon);
    } catch (IOException e) {
        e.printStackTrace();
    }

    // Load background images
    Image welcomeBg = null;
    Image mainBg = null;
    try {
        welcomeBg = ImageIO.read(new File("C:\\Users\\sanji\\Downloads\\JobQuest.png"));
        mainBg = ImageIO.read(new File("C:\\Users\\sanji\\Downloads\\EE.jpg"));
    } catch (IOException e) {
        e.printStackTrace();
    }

    welcomeBackgroundPanel = new BackgroundPanel(welcomeBg);
    welcomeBackgroundPanel.setLayout(new BorderLayout());

    mainBackgroundPanel = new BackgroundPanel(mainBg);
    mainBackgroundPanel.setLayout(new BorderLayout());

    createWelcomePanel();
    createLoginPanel();
    createRegisterPanel();
    createRoleSelectionPanel();

    // Initialize all panels with back navigation and shared applications
    employerPanel = new Employer(sharedApplications, this::showRoleSelectionPanel);
    adminPanel = new AdminPanel(this::showRoleSelectionPanel);
    jobSeekerPanel = new JobSeekerPanel(sharedApplications, this::showRoleSelectionPanel);

    welcomeBackgroundPanel.add(welcomePanel, BorderLayout.CENTER);
    setContentPane(welcomeBackgroundPanel);

    // Show the frame
    setVisible(true);
}

private void createWelcomePanel() {
    welcomePanel = new JPanel();
    welcomePanel.setLayout(new BoxLayout(welcomePanel, BoxLayout.Y_AXIS));
    welcomePanel.setOpaque(false);
    welcomePanel.setBorder(BorderFactory.createEmptyBorder(100, 0, 100, 100));
    
    welcomePanel.add(Box.createVerticalGlue());
    
    JPanel contentPanel = new JPanel();
    contentPanel.setLayout(new BoxLayout(contentPanel, BoxLayout.Y_AXIS));
    contentPanel.setOpaque(false);
    contentPanel.setAlignmentX(Component.CENTER_ALIGNMENT);
    
    JLabel label = new JLabel("Welcome To JobQuest!", SwingConstants.CENTER);
    label.setFont(new Font("Times New Roman", Font.BOLD, 40));
    label.setForeground(Color.WHITE);
    label.setAlignmentX(Component.CENTER_ALIGNMENT);
    label.setMaximumSize(new Dimension(600, 50));
    contentPanel.add(label);
    
    contentPanel.add(Box.createRigidArea(new Dimension(0, 50)));
    
    JButton btnLogin = new JButton("Login");
    btnLogin.setBackground(Color.decode("#6caf5f"));
    btnLogin.setFont(new Font("Times New Roman", Font.PLAIN, 18));
    btnLogin.setForeground(Color.WHITE);
    btnLogin.setMaximumSize(new Dimension(300, 70));
    btnLogin.setAlignmentX(Component.CENTER_ALIGNMENT);
    contentPanel.add(btnLogin);
    
    contentPanel.add(Box.createRigidArea(new Dimension(0, 30)));
    
    JButton btnRegister = new JButton("Register");
    btnRegister.setBackground(Color.decode("#6caf5f"));
    btnRegister.setFont(new Font("Times New Roman", Font.PLAIN, 18));
    btnRegister.setForeground(Color.WHITE);
    btnRegister.setMaximumSize(new Dimension(300, 70));
    btnRegister.setAlignmentX(Component.CENTER_ALIGNMENT);
    contentPanel.add(btnRegister);
    
    JPanel horizontalContainer = new JPanel();
    horizontalContainer.setLayout(new BoxLayout(horizontalContainer, BoxLayout.X_AXIS));
    horizontalContainer.setOpaque(false);
    horizontalContainer.add(Box.createHorizontalGlue());
    horizontalContainer.add(contentPanel);
    horizontalContainer.add(Box.createRigidArea(new Dimension(50, 0)));
    
    welcomePanel.add(horizontalContainer);
    welcomePanel.add(Box.createVerticalGlue());
    
    btnLogin.addActionListener(e -> showLoginPanel());
    btnRegister.addActionListener(e -> showRegisterPanel());
}

private void createLoginPanel() {
    loginPanel = new JPanel();
    loginPanel.setLayout(new BoxLayout(loginPanel, BoxLayout.Y_AXIS));
    loginPanel.setOpaque(false);
    loginPanel.setBorder(BorderFactory.createEmptyBorder(50, 150, 50, 150));

    JLabel label = new JLabel("Login", SwingConstants.CENTER);
    label.setFont(new Font("Times New Roman", Font.BOLD, 26));
    label.setForeground(Color.WHITE);
    label.setAlignmentX(Component.CENTER_ALIGNMENT);
    label.setMaximumSize(new Dimension(400, 40));
    loginPanel.add(label);

    loginPanel.add(Box.createRigidArea(new Dimension(0, 30)));

    JLabel lblUser = new JLabel("Username:");
    lblUser.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    lblUser.setForeground(Color.WHITE);
    lblUser.setAlignmentX(Component.CENTER_ALIGNMENT);
    lblUser.setMaximumSize(new Dimension(400, 25));
    loginPanel.add(lblUser);

    JTextField txtUser = new JTextField();
    txtUser.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    txtUser.setMaximumSize(new Dimension(400, 30));
    loginPanel.add(txtUser);

    loginPanel.add(Box.createRigidArea(new Dimension(0, 20)));

    JLabel lblPass = new JLabel("Password:");
    lblPass.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    lblPass.setForeground(Color.WHITE);
    lblPass.setAlignmentX(Component.CENTER_ALIGNMENT);
    lblPass.setMaximumSize(new Dimension(400, 25));
    loginPanel.add(lblPass);

    JPasswordField txtPass = new JPasswordField();
    txtPass.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    txtPass.setMaximumSize(new Dimension(400, 30));
    loginPanel.add(txtPass);

    loginPanel.add(Box.createRigidArea(new Dimension(0, 30)));

    JPanel btnPanel = new JPanel(new FlowLayout(FlowLayout.CENTER, 20, 0));
    btnPanel.setOpaque(false);

    JButton btnSubmit = new JButton("Login");
    btnSubmit.setBackground(Color.decode("#6caf5f"));
    btnSubmit.setFont(new Font("Times New Roman", Font.BOLD, 18));
    btnSubmit.setForeground(Color.WHITE);
    btnSubmit.setPreferredSize(new Dimension(120, 40));
    btnPanel.add(btnSubmit);

    JButton btnBack = new JButton("Back");
    btnBack.setBackground(Color.decode("#6caf5f"));
    btnBack.setFont(new Font("Times New Roman", Font.BOLD, 18));
    btnBack.setForeground(Color.WHITE);
    btnBack.setPreferredSize(new Dimension(120, 40));
    btnPanel.add(btnBack);

    loginPanel.add(btnPanel);

    btnSubmit.addActionListener(e -> {
        String username = txtUser.getText().trim();
        String password = new String(txtPass.getPassword());

        if (username.isEmpty() || password.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Please enter username and password.");
            return;
        }

        if (!userDatabase.containsKey(username)) {
            JOptionPane.showMessageDialog(this, "Username not found.");
        } else if (!userDatabase.get(username).equals(password)) {
            JOptionPane.showMessageDialog(this, "Incorrect password.");
        } else {
            showRoleSelectionPanel();
        }
    });

    btnBack.addActionListener(e -> showWelcomePanel());
}

private void createRegisterPanel() {
    registerPanel = new JPanel();
    registerPanel.setLayout(new BoxLayout(registerPanel, BoxLayout.Y_AXIS));
    registerPanel.setOpaque(false);
    registerPanel.setBorder(BorderFactory.createEmptyBorder(50, 150, 50, 150));

    JLabel label = new JLabel("Register", SwingConstants.CENTER);
    label.setFont(new Font("Times New Roman", Font.BOLD, 26));
    label.setForeground(Color.WHITE);
    label.setAlignmentX(Component.CENTER_ALIGNMENT);
    label.setMaximumSize(new Dimension(400, 40));
    registerPanel.add(label);

    registerPanel.add(Box.createRigidArea(new Dimension(0, 30)));

    JLabel lblUser = new JLabel("Username:");
    lblUser.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    lblUser.setForeground(Color.WHITE);
    lblUser.setAlignmentX(Component.CENTER_ALIGNMENT);
    lblUser.setMaximumSize(new Dimension(400, 25));
    registerPanel.add(lblUser);

    JTextField txtUser = new JTextField();
    txtUser.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    txtUser.setMaximumSize(new Dimension(400, 30));
    registerPanel.add(txtUser);

    registerPanel.add(Box.createRigidArea(new Dimension(0, 20)));

    JLabel lblPass = new JLabel("Password:");
    lblPass.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    lblPass.setForeground(Color.WHITE);
    lblPass.setAlignmentX(Component.CENTER_ALIGNMENT);
    lblPass.setMaximumSize(new Dimension(400, 25));
    registerPanel.add(lblPass);

    JPasswordField txtPass = new JPasswordField();
    txtPass.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    txtPass.setMaximumSize(new Dimension(400, 30));
    registerPanel.add(txtPass);

    registerPanel.add(Box.createRigidArea(new Dimension(0, 20)));

    JLabel lblPassConfirm = new JLabel("Confirm Password:");
    lblPassConfirm.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    lblPassConfirm.setForeground(Color.WHITE);
    lblPassConfirm.setAlignmentX(Component.CENTER_ALIGNMENT);
    lblPassConfirm.setMaximumSize(new Dimension(400, 25));
    registerPanel.add(lblPassConfirm);

    JPasswordField txtPassConfirm = new JPasswordField();
    txtPassConfirm.setFont(new Font("Times New Roman", Font.PLAIN, 16));
    txtPassConfirm.setMaximumSize(new Dimension(400, 30));
    registerPanel.add(txtPassConfirm);

    registerPanel.add(Box.createRigidArea(new Dimension(0, 30)));

    JPanel btnPanel = new JPanel(new FlowLayout(FlowLayout.CENTER, 20, 0));
    btnPanel.setOpaque(false);

    JButton btnSubmit = new JButton("Register");
    btnSubmit.setBackground(Color.decode("#6caf5f"));
    btnSubmit.setFont(new Font("Times New Roman", Font.BOLD, 18));
    btnSubmit.setForeground(Color.WHITE);
    btnSubmit.setPreferredSize(new Dimension(120, 40));
    btnPanel.add(btnSubmit);

    JButton btnBack = new JButton("Back");
    btnBack.setBackground(Color.decode("#6caf5f"));
    btnBack.setFont(new Font("Times New Roman", Font.BOLD, 18));
    btnBack.setForeground(Color.WHITE);
    btnBack.setPreferredSize(new Dimension(120, 40));
    btnPanel.add(btnBack);

    registerPanel.add(btnPanel);

    btnSubmit.addActionListener(e -> {
        String username = txtUser.getText().trim();
        String password = new String(txtPass.getPassword());
        String passwordConfirm = new String(txtPassConfirm.getPassword());

        if (username.isEmpty() || password.isEmpty() || passwordConfirm.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Please fill in all fields.");
            return;
        }

        if (userDatabase.containsKey(username)) {
            JOptionPane.showMessageDialog(this, "Username already exists.");
            return;
        }

        if (!password.equals(passwordConfirm)) {
            JOptionPane.showMessageDialog(this, "Passwords do not match.");
            return;
        }

        userDatabase.put(username, password);
        JOptionPane.showMessageDialog(this, "Registration successful! Please login.");
        showLoginPanel();
    });

    btnBack.addActionListener(e -> showWelcomePanel());
}

private void createRoleSelectionPanel() {
    roleSelectionPanel = new JPanel();
    roleSelectionPanel.setLayout(new BoxLayout(roleSelectionPanel, BoxLayout.Y_AXIS));
    roleSelectionPanel.setOpaque(false);
    roleSelectionPanel.setBorder(BorderFactory.createEmptyBorder(50, 0, 0, 0));

    JLabel label = new JLabel("Select your role", SwingConstants.CENTER);
    label.setFont(new Font("Times New Roman", Font.BOLD, 30));
    label.setForeground(Color.WHITE);
    label.setAlignmentX(Component.CENTER_ALIGNMENT);
    label.setMaximumSize(new Dimension(400, 40));
    roleSelectionPanel.add(label);

    roleSelectionPanel.add(Box.createRigidArea(new Dimension(0, 40)));

    String[] roles = {"Jobseeker", "Employer", "Admin"};

    for (String role : roles) {
        JButton btn = new JButton(role);
        btn.setBackground(Color.decode("#6caf5f"));
        btn.setFont(new Font("Times New Roman", Font.PLAIN, 25));
        btn.setForeground(Color.WHITE);
        btn.setMaximumSize(new Dimension(400, 50));
        btn.setAlignmentX(Component.CENTER_ALIGNMENT);
        roleSelectionPanel.add(btn);
        roleSelectionPanel.add(Box.createRigidArea(new Dimension(0, 20)));

        btn.addActionListener(e -> {
            String selectedRole = ((JButton) e.getSource()).getText();
            switch (selectedRole) {
                case "Employer":
                    showEmployer();
                    break;
                case "Admin":
                    showAdmin();
                    break;
                case "Jobseeker":
                    showJobSeeker();
                    break;
            }
        });
    }
}

private void showWelcomePanel() {
    setContentPane(welcomeBackgroundPanel);
    welcomeBackgroundPanel.removeAll();
    welcomeBackgroundPanel.add(welcomePanel, BorderLayout.CENTER);
    revalidate();
    repaint();
}

private void showLoginPanel() {
    setContentPane(mainBackgroundPanel);
    mainBackgroundPanel.removeAll();
    mainBackgroundPanel.add(loginPanel, BorderLayout.CENTER);
    revalidate();
    repaint();
}

private void showRegisterPanel() {
    setContentPane(mainBackgroundPanel);
    mainBackgroundPanel.removeAll();
    mainBackgroundPanel.add(registerPanel, BorderLayout.CENTER);
    revalidate();
    repaint();
}

private void showRoleSelectionPanel() {
    setContentPane(mainBackgroundPanel);
    mainBackgroundPanel.removeAll();
    mainBackgroundPanel.add(roleSelectionPanel, BorderLayout.CENTER);
    revalidate();
    repaint();
}

private void showEmployer() {
    setContentPane(mainBackgroundPanel);
    mainBackgroundPanel.removeAll();
    mainBackgroundPanel.add(employerPanel, BorderLayout.CENTER);
    revalidate();
    repaint();
}

private void showAdmin() {
    setContentPane(mainBackgroundPanel);
    mainBackgroundPanel.removeAll();
    mainBackgroundPanel.add(adminPanel, BorderLayout.CENTER);
    revalidate();
    repaint();
}

private void showJobSeeker() {
    setContentPane(mainBackgroundPanel);
    mainBackgroundPanel.removeAll();
    mainBackgroundPanel.add(jobSeekerPanel, BorderLayout.CENTER);
    revalidate();
    repaint();
}
   public List<Application> getSharedApplications() {
    return sharedApplications;
}


public static void main(String[] args) {
    SwingUtilities.invokeLater(() -> {
        new HomePage();
    });
}
