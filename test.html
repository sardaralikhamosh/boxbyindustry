    <style>
        /* Unique prefix for all classes to avoid WordPress conflicts */
        .telementor-nl-container {
            display: flex;
            max-width: 100%;
            margin: 20px 0;
            font-family: 'Figtree Normal', sans-serif;
        }
        
        .telementor-nl-input {
            flex: 1;
            padding: 12px 15px;
            border: 1px solid #ccc;
            background: transparent !important;
        
           
            font-size: 16px;
            outline: none;
            min-width: 0; /* Prevents flex item from overflowing */
            height: auto; /* Override potential WordPress styling */
            line-height: normal; /* Override potential WordPress styling */
            box-shadow: none !important; /* Override potential WordPress styling */
            border-radius: none; /* Override potential WordPress styling */
            appearance: none; /* Override potential WordPress styling */
            -webkit-appearance: none; /* Override potential WordPress styling */
        }
        
        .telementor-nl-button {
            margin-left: 5px;
            background-color: #A80606 !important;
            color: white !important;
            border: none;
            border-radius: 4px !important;
            padding: 12px 25px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            text-transform: uppercase;
            white-space: nowrap;
            transition: background-color 0.3s;
            box-shadow: none; /* Override potential WordPress styling */
            text-shadow: none; /* Override potential WordPress styling */
            border-radius: 0; /* Override potential WordPress styling */
            line-height: normal; /* Override potential WordPress styling */
            height: auto; /* Override potential WordPress styling */
        }
        
        .telementor-nl-button:hover {
            background-color: #A80606 !important;
        }
        
        .telementor-nl-response {
            margin-top: 10px;
            font-size: 14px;
            display: none;
            font-weight: normal; /* Override potential WordPress styling */
        }
        
        .telementor-nl-success {
            color: green;
        }
        
        .telementor-nl-error {
            color: #b80000;
        }
        
        /* !important flags used where WordPress themes often override */
        .telementor-nl-input:focus {
            border-color: #ccc !important;
            box-shadow: none !important;
            outline: none !important;
        }
        
        /* Responsive styles */
        @media (max-width: 480px) {
            .telementor-nl-container {
                flex-direction: column;
            }
            
            .telementor-nl-input {
                border-right: 1px solid #ccc;
                border-bottom: none;
                width: 100%;
            }
            
            .telementor-nl-button {
                width: 100%;
                margin-top: 5px !important;
                margin-left: 0 !important;
            }
        }
    </style>
    <div class="telementor-nl-container">
        <input type="email" class="telementor-nl-input" placeholder="Enter your email" aria-label="Email for newsletter subscription">
        <button type="button" class="telementor-nl-button">Subscribe</button>
    </div>
    <div class="telementor-nl-response"></div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const telementorButton = document.querySelector('.telementor-nl-button');
            const telementorInput = document.querySelector('.telementor-nl-input');
            const telementorResponse = document.querySelector('.telementor-nl-response');
            
            if (telementorButton && telementorInput && telementorResponse) {
                telementorButton.addEventListener('click', function() {
                    handleSubscription();
                });
                
                // Also submit on Enter key
                telementorInput.addEventListener('keypress', function(e) {
                    if (e.key === 'Enter') {
                        handleSubscription();
                    }
                });
                
                function handleSubscription() {
                    const email = telementorInput.value.trim();
                    
                    // Basic email validation
                    if (!email || !isValidEmail(email)) {
                        showTelementorMessage('Please enter a valid email address.', 'telementor-nl-error');
                        return;
                    }
                    
                    // Here you would typically send this to your WordPress backend
                    // This is a placeholder for demonstration purposes
                    // In a real implementation, you would integrate with your WordPress newsletter system
                    
                    // Simulate success
                    showTelementorMessage('Thank you for subscribing!', 'telementor-nl-success');
                    telementorInput.value = '';
                }
                
                function isValidEmail(email) {
                    const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
                    return re.test(email);
                }
                
                function showTelementorMessage(message, type) {
                    telementorResponse.textContent = message;
                    telementorResponse.className = 'telementor-nl-response ' + type;
                    telementorResponse.style.display = 'block';
                    
                    // Hide message after 5 seconds
                    setTimeout(() => {
                        telementorResponse.style.display = 'none';
                    }, 5000);
                }
            }
        });
    </script>